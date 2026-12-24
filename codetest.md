# Managing OpenShift Egress Traffic with EgressIP and EgressFirewall

## Introduction

Applications running in an OpenShift cluster often need to communicate with services outside the cluster. In enterprise environments, external services may require connections to originate from a known source IP address. At the same time, platform teams may need to restrict which external destinations workloads can reach.

OpenShift provides two resources that help address these requirements:

- **EgressIP** assigns a specified source IP address to selected namespace traffic leaving the cluster.
- **EgressFirewall** controls the external destinations that pods in a namespace can access.

This article covers both resources and documents the configuration and connectivity tests I performed in my lab. The examples use the addresses, node names, project names, and command output from that environment.

## Network architecture and traffic flow

The diagrams below show the logical traffic path for the lab examples. They are conceptual views of the configuration, not a packet-level representation of every OVN-Kubernetes implementation detail.

### 1. EgressIP architecture

In this lab, the application pod runs in the `egress-test` namespace. The namespace label matches the EgressIP resource selector, and the configured address `172.16.200.10` is assigned to an eligible node. Matching outbound traffic uses that EgressIP as its source address when it reaches the external service.

```mermaid
flowchart LR
    subgraph OCP["OpenShift cluster"]
        subgraph NS["Namespace: egress-test"]
            POD["Application pod<br/>db-client"]
            LABEL["Namespace label<br/>allow=external-db"]
        end
        EIP["EgressIP resource<br/>egress-external-db<br/>172.16.200.10"]
        subgraph NODES["Eligible nodes"]
            NODE1["Worker node 1<br/>EgressIP assigned"]
            NODE2["Worker node 2<br/>Eligible for assignment"]
            NODE3["Worker node 3<br/>Eligible for assignment"]
        end
        OVN["OVN-Kubernetes<br/>egress handling"]
        POD --> OVN
        LABEL -. matches selector .-> EIP
        EIP --> NODE1
        NODE1 -. assignment can move<br/>when conditions require .-> NODE2
        NODE1 -. eligible alternative .-> NODE3
        OVN --> NODE1
    end
    NODE1 -->|"Source IP: 172.16.200.10"| EXT["External service<br/>10.10.10.105:8080"]
```

**Architecture notes:**

- The namespace selector determines which namespaces are selected by the EgressIP resource.
- The `k8s.ovn.org/egress-assignable` label identifies nodes eligible to host an EgressIP.
- In the example output, `172.16.200.10` is assigned to `ns-test-worker-1`. The diagram uses generic worker-node labels for readability.
- The external service should observe `172.16.200.10` as the source IP for matching traffic, as shown in the lab log.
- The address is assigned to an eligible node; it is not an address configured inside the application pod.

### 2. EgressIP traffic flow

The following sequence summarizes the logical flow for a request from a selected namespace:

```mermaid
flowchart TD
    A["Application pod sends request"] --> B["Pod belongs to egress-test namespace"]
    B --> C{"Does namespace match<br/>allow=external-db?"}
    C -- "No" --> D["Request follows normal cluster egress path"]
    C -- "Yes" --> E["EgressIP resource selects namespace traffic"]
    E --> F["OVN-Kubernetes applies EgressIP handling"]
    F --> G["Traffic exits using assigned EgressIP<br/>172.16.200.10"]
    G --> H["External service<br/>10.10.10.105:8080"]
    H --> I["Service log records source IP<br/>172.16.200.10"]
```

The key validation point is the source address recorded by the external service. In my test, the log entries after applying EgressIP showed `172.16.200.10`.

### 3. EgressFirewall architecture and decision flow

EgressFirewall controls which external destinations are allowed for pods in the namespace where the resource is created. In the example below, traffic to `google.com`, `pocketinfra.com`, and `10.10.10.105/32` matches Allow rules. Other IPv4 destinations match the final catch-all Deny rule.

```mermaid
flowchart LR
    subgraph OCP["OpenShift cluster"]
        POD["Pod in namespace<br/>egress-test"]
        EF["EgressFirewall resource<br/>name: default"]
        OVN["OVN-Kubernetes<br/>egress policy enforcement"]
        POD --> EF --> OVN
    end
    OVN -->|"Allowed: google.com"| GOOGLE["google.com:443"]
    OVN -->|"Allowed: pocketinfra.com"| POCKET["pocketinfra.com:443"]
    OVN -->|"Allowed: 10.10.10.105/32"| TEST["10.10.10.105"]
    OVN -. "Other IPv4 destinations denied" .-> DENY["Traffic blocked"]
```

```mermaid
flowchart TD
    A["Pod initiates outbound connection"] --> B["EgressFirewall rules are evaluated in order"]
    B --> C{"Matches an Allow rule?"}
    C -- "Yes" --> D["Connection is permitted by EgressFirewall"]
    C -- "No" --> E{"Matches catch-all Deny rule?"}
    E -- "Yes" --> F["Connection is denied"]
    E -- "No" --> G["No matching rule in this example"]
```

**Important distinction:**

- **EgressIP** determines the source IP address used for selected outbound traffic.
- **EgressFirewall** controls which destinations are permitted.
- They solve different problems and can be used together. The diagrams describe their logical roles; they do not claim a specific internal packet-processing order.
- The example catch-all rule is IPv4-only (`0.0.0.0/0`). Validate IPv6 handling separately if IPv6 is enabled in your cluster.

## 1. EgressIP

### Why use EgressIP?

External services, such as legacy databases or third-party APIs, may allow connections only from specific, approved IP addresses. When pods communicate with these services from different nodes, the source IP address seen by the external service can vary.

The EgressIP resource provides a predictable source IP address for egress traffic from selected namespaces. This can help satisfy external firewall allow-list requirements while retaining the flexibility to reschedule workloads across nodes.

### Prerequisites

Before configuring EgressIP, check the following:

- The cluster networking implementation and OpenShift release support EgressIP.
- You have permission to label nodes and create EgressIP resources.
- The intended egress IP address is reserved for this purpose and does not conflict with another device.
- The address is valid for the relevant node network, and the upstream network is configured according to the requirements of your cluster networking implementation.

> **Technical verification required:** Confirm the EgressIP network requirements for the exact OpenShift release and OVN-Kubernetes configuration in your environment. Do not select an address solely because it appears to be unused in the cluster.

### 1.1 Mark eligible nodes as egress-assignable

In my lab, I used the following worker nodes:

```bash
oc label node ns-test-worker-1 k8s.ovn.org/egress-assignable=""
oc label node ns-test-worker-2 k8s.ovn.org/egress-assignable=""
oc label node ns-test-worker-3 k8s.ovn.org/egress-assignable=""
```

To list the worker nodes:

```bash
oc get nodes -l node-role.kubernetes.io/worker
```

### 1.2 Create the EgressIP resource

The following EgressIP resource requests the address `172.16.200.10` for namespaces with the label `allow=external-db`.

Create a file named `egress-test.yaml`:

```yaml
apiVersion: k8s.ovn.org/v1
kind: EgressIP
metadata:
  name: egress-external-db
spec:
  egressIPs:
    - 172.16.200.10
  namespaceSelector:
    matchLabels:
      allow: external-db
```

Apply the configuration:

```bash
oc apply -f egress-test.yaml
```

### 1.3 Label the target namespace

The namespace label must match the selector in the EgressIP resource:

```bash
oc label namespace project-name allow=external-db
```

All matching pods in the `project-name` namespace are selected for the configured egress IP.

### 1.4 Verify the EgressIP assignment

Check the resource:

```bash
oc get egressip egress-external-db
```

Example output from my lab:

```text
NAME                 EGRESSIPS       ASSIGNED NODE      ASSIGNED EGRESSIPS
egress-external-db   172.16.200.10   ns-test-worker-1   172.16.200.10
```

For a single configured EgressIP address, the address is assigned to one eligible node at a time. If that node becomes unavailable, OpenShift can reassign the address to another eligible node, subject to the cluster's EgressIP health and network configuration.

> **Technical verification required:** My original lab note records that the address moved to another node after the assigned node rebooted. Treat this as observed lab behaviour, not a guarantee of immediate failover. Verify failover behaviour and timing on your OpenShift release and network.

## 2. EgressIP: Practical lab exercise

In this exercise, I used an HTTP service outside the cluster to observe the source IP address of requests sent by a pod.

### 2.1 Prepare the external test service

Install and configure an HTTP or database test application on a bastion host or another machine reachable from the cluster.

The endpoint used in my lab was:

```text
10.10.10.105:8080
```

### 2.2 Label the eligible nodes

List the worker nodes:

```bash
oc get nodes -l node-role.kubernetes.io/worker
```

Label the nodes that can host the EgressIP:

```bash
oc label node ns-test-worker-1 k8s.ovn.org/egress-assignable=""
oc label node ns-test-worker-2 k8s.ovn.org/egress-assignable=""
oc label node ns-test-worker-3 k8s.ovn.org/egress-assignable=""
```

### 2.3 Apply the EgressIP configuration

Create `egress-test.yaml`:

```yaml
apiVersion: k8s.ovn.org/v1
kind: EgressIP
metadata:
  name: egress-external-db
spec:
  egressIPs:
    - 172.16.200.10
  namespaceSelector:
    matchLabels:
      allow: external-db
```

Apply the resource and check its assignment:

```bash
oc apply -f egress-test.yaml
oc get egressips.k8s.ovn.org
```

Example output:

```text
NAME                 EGRESSIPS       ASSIGNED NODE      ASSIGNED EGRESSIPS
egress-external-db   172.16.200.10   ns-test-worker-1   172.16.200.10
```

### 2.4 Create and label the test project

Create the project and apply the label used by the EgressIP selector:

```bash
oc new-project egress-test
oc label project/egress-test allow=external-db
```

### 2.5 Deploy the test application

Deploy an HTTP workload:

```bash
oc new-app --name db-client httpd
oc get pods
```

Example pod output from my lab:

```text
NAME                        READY   STATUS    RESTARTS   AGE
db-client-5685c658b8-hzj75  1/1     Running   0          20m
```

### 2.6 Test connectivity before applying EgressIP

From the application pod, connect to the external test service:

```bash
oc rsh db-client-5685c658b8-hzj75 curl 10.10.10.105:8080
```

Check the HTTP service logs on the bastion host or on the machine where the service is running.

Before EgressIP was applied, my test service logged the node IP address as the source address:

```text
[root@service ~]# podman logs -f d9989d28875a
172.16.200.160 - - [24/Dec/2026:16:42:36 +0000] "GET / HTTP/1.1" 200 85767 "-" "curl/7.61.1"
172.16.200.160 - - [24/Dec/2026:16:44:29 +0000] "GET / HTTP/1.1" 200 85767 "-" "curl/7.61.1"
172.16.200.160 - - [24/Dec/2026:17:03:19 +0000] "GET / HTTP/1.1" 200 85767 "-" "curl/7.61.1"
```

I also checked the pod and node placement:

```bash
oc get pods -o wide
oc get nodes -o wide
```

Example output from my lab:

```text
NAME                        READY   STATUS    RESTARTS   AGE   IP             NODE
db-client-5685c658b8-hzj75  1/1     Running   0          25m   10.128.1.249   ns-test-master-0

NAME               STATUS   ROLES                         AGE    VERSION    INTERNAL-IP      EXTERNAL-IP
ns-test-master-0   Ready    control-plane,master,worker   148d   v1.32.13   172.16.200.160   <none>
ns-test-worker-1   Ready    worker                        148d   v1.32.13   172.16.200.161   <none>
```

The pod was running on `ns-test-master-0`, whose internal IP was `172.16.200.160`. The external service recorded that address in this test.

### 2.7 Test connectivity after applying EgressIP

Run the request again from the pod:

```bash
oc rsh db-client-5685c658b8-hzj75 curl 10.10.10.105:8080
```

Check the external service logs again:

```bash
podman logs -f d9989d28875a
```

The following log entries were captured during my lab test:

```text
[root@service ~]# podman logs -f d9989d28875a
10.10.10.110 - - [24/Dec/2026:16:27:20 +0000] "GET / HTTP/1.1" 200 85767 "-" "curl/8.12.1"
192.168.200.2 - - [24/Dec/2026:16:27:35 +0000] "GET / HTTP/1.1" 200 85767 "-" "Mozilla/5.0 (Macintosh; Intel Mac OS X 10_15_7) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/159.0.0.0 Safari/537.36"
192.168.200.2 - - [24/Dec/2026:16:27:35 +0000] "GET /favicon.ico HTTP/1.1" 404 196 "http://10.10.10.105:8080/" "Mozilla/5.0 (Macintosh; Intel Mac OS X 10_15_7) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/159.0.0.0 Safari/537.36"
192.168.200.2 - - [24/Dec/2026:16:28:27 +0000] "-" 408 - "-" "-"
172.16.200.160 - - [24/Dec/2026:16:42:36 +0000] "GET / HTTP/1.1" 200 85767 "-" "curl/7.61.1"
172.16.200.160 - - [24/Dec/2026:16:44:29 +0000] "GET / HTTP/1.1" 200 85767 "-" "curl/7.61.1"
172.16.200.160 - - [24/Dec/2026:17:03:19 +0000] "GET / HTTP/1.1" 200 85767 "-" "curl/7.61.1"

=================================

172.16.200.10 - - [24/Dec/2026:17:13:08 +0000] "GET / HTTP/1.1" 200 85767 "-" "curl/7.61.1"
172.16.200.10 - - [24/Dec/2026:17:12:09 +0000] "GET / HTTP/1.1" 200 85767 "-" "curl/7.61.1"
```

The final two entries show requests arriving with the configured EgressIP address, `172.16.200.10`, as the source IP.

**Expected outcome:** When the EgressIP configuration is active and the test pod belongs to a namespace matching the selector, the external service should see the configured EgressIP as the source address for matching egress traffic.

> **Lab evidence to verify:** The captured log also contains requests from other source addresses and timestamps. I have retained the output, but the source of each request should be confirmed before treating the entire log as a direct before-and-after comparison. The two entries showing `172.16.200.10` are the relevant evidence for the configured EgressIP.

## 3. EgressFirewall

### Why use EgressFirewall?

Kubernetes NetworkPolicy resources are commonly used to control traffic between pods. In a multitenant OpenShift cluster, you may also need to control which external destinations workloads can reach.

For example, a project may need access to approved external services but should not have unrestricted internet access. OpenShift provides the EgressFirewall resource to apply egress rules at the project (namespace) level.

### Prerequisites

- The cluster uses the OVN-Kubernetes network plugin and supports EgressFirewall.
- You have permission to create or update EgressFirewall resources in the target project.
- You know which external DNS names and IP ranges the workloads must access.
- You have identified any cluster services or endpoints that workloads must continue to reach.

### 3.1 Key constraints and behaviour

Keep these points in mind when configuring EgressFirewall:

- Only one EgressFirewall resource can be created in a namespace. Update the existing resource when you need to change its rules.
- The EgressFirewall resource must be named `default`.
- Its rules apply to pods in the namespace where the resource is created.
- The original article states a maximum of 8,000 rules in a single EgressFirewall resource. Verify this limit against the OpenShift release you are running.
- EgressFirewall rules do not govern traffic that passes through OpenShift routers.
- The original lab notes state that users who can create Route resources may be able to bypass egress restrictions by routing traffic through a router. Verify this behaviour and the applicable security controls for your OpenShift version before relying on EgressFirewall as the only control.

> **Technical verification required:** EgressFirewall behaviour and limits can be release-dependent. Check the documentation for the exact OpenShift version deployed in your environment, especially for router-related traffic and the rule limit.

### 3.2 Create the EgressFirewall resource

The following example allows traffic to `google.com`, `pocketinfra.com`, and the IP address `10.10.10.105`. The final rule denies traffic to all other IPv4 destinations.

Create a file named `egress-firewall.yaml`:

```yaml
apiVersion: k8s.ovn.org/v1
kind: EgressFirewall
metadata:
  name: default
  namespace: egress-test
spec:
  egress:
    - type: Allow
      to:
        dnsName: google.com
    - type: Allow
      to:
        dnsName: pocketinfra.com
    - type: Allow
      to:
        cidrSelector: 10.10.10.105/32
    - type: Deny
      to:
        cidrSelector: 0.0.0.0/0
```

Apply the configuration:

```bash
oc apply -f egress-firewall.yaml
```

Example output:

```text
egressfirewall.k8s.ovn.org/default created
```

### 3.3 Verify the EgressFirewall resource

Check its status:

```bash
oc get egressfirewall -n egress-test
```

Example output from my lab:

```text
NAME      EGRESSFIREWALL STATUS
default   EgressFirewall Rules applied
```

Inspect the resource:

```bash
oc describe egressfirewalls.k8s.ovn.org
```

Example output from my lab:

```text
Name:         default
Namespace:    egress-test
Labels:       <none>
Annotations:  <none>
API Version:  k8s.ovn.org/v1
Kind:         EgressFirewall
Metadata:
  Creation Timestamp:  2026-12-24T17:21:47Z
  Generation:          1
  Resource Version:    107073622
  UID:                 a81cc74f-5a85-4bd9-a51f-023fd8757298
Spec:
  Egress:
    To:
      Dns Name:  google.com
    Type:        Allow
    To:
      Dns Name:  pocketinfra.com
    Type:        Allow
    To:
      cidrSelector: 10.10.10.105/32
    Type:        Allow
    To:
      cidrSelector: 0.0.0.0/0
    Type:        Deny
Status:
  Messages:
    ns-test-worker-1: EgressFirewall Rules applied
    ns-test-master-0: EgressFirewall Rules applied
  Status:  EgressFirewall Rules applied
Events:    <none>
```

### 3.4 Consider required cluster access

A catch-all deny rule such as `0.0.0.0/0` blocks traffic to destinations that have not matched an earlier allow rule. Consider all required destinations before applying it.

My original lab note specifically calls out OpenShift API server endpoints. Confirm whether workloads in your environment need to reach the API server or other cluster services, identify the actual destination addresses and ports, and add the necessary allow rules before the catch-all deny rule where applicable.

Do not copy API addresses from another cluster. Use the endpoints and network ranges that apply to your own environment.

## 4. EgressFirewall: Practical connectivity test

Switch to the test project:

```bash
oc project egress-test
```

Get the current pod name:

```bash
oc get pods
```

Open a shell in the test pod, using the pod name returned by the previous command:

```bash
oc rsh <pod-name>
```

### 4.1 Test an allowed destination

From inside the pod, test the allowed DNS name:

```bash
curl -v telnet://google.com:443
```

Example output from my lab:

```text
sh-4.4$ curl -v telnet://google.com:443
* Rebuilt URL to: telnet://google.com:443/
*   Trying 142.250.145.102...
* TCP_NODELAY set
* Connected to google.com (142.250.145.102) port 443 (#0)
```

Test the second allowed DNS name:

```bash
curl -v telnet://pocketinfra.com:443
```

Example output:

```text
sh-4.4$ curl -v telnet://pocketinfra.com:443
* Rebuilt URL to: telnet://pocketinfra.com:443/
*   Trying 104.21.20.71...
* TCP_NODELAY set
* Connected to pocketinfra.com (104.21.20.71) port 443 (#0)
```

### 4.2 Test a destination that is not allowed

Try connecting to a destination that is not included in the Allow rules:

```bash
curl -v telnet://redhat.com:443
```

Example output from my lab:

```text
sh-4.4$ curl -v telnet://redhat.com:443
* Rebuilt URL to: telnet://redhat.com:443/
*   Trying 52.200.142.250...
* TCP_NODELAY set
```

In this test, the output did not reach the `Connected to` message before I stopped the command.

**Expected outcome:** Connections to destinations matched by an Allow rule should be permitted. Traffic matching the final Deny rule should be blocked.

> **Testing note:** A connection that remains pending is not, by itself, conclusive proof that EgressFirewall blocked it. Repeat the test with an appropriate timeout and check the client result and relevant network logs. Also verify DNS resolution separately, because a DNS failure and an egress policy drop can look similar from the client side.

## 5. Troubleshooting checklist

### EgressIP

- Confirm that the target namespace has the label specified by `namespaceSelector`.
- Confirm that eligible nodes have the `k8s.ovn.org/egress-assignable` label.
- Check the EgressIP resource and confirm that the address is assigned to a node.
- Confirm that the selected IP address is valid for the relevant network and does not conflict with another host.
- Check that the external service is reachable from the cluster network.
- Inspect the external service logs to identify the source IP address it receives.
- When testing failover, check the EgressIP assignment after the node becomes unavailable and allow time for the platform to reconcile the assignment.

### EgressFirewall

- Confirm that the resource is named `default` and is in the intended namespace.
- Check that the resource status reports that the rules have been applied.
- Review the rules in order. Ensure that required destinations have matching Allow rules before the catch-all Deny rule.
- Confirm that DNS names resolve from the test pod and that the policy's DNS names match the destinations being tested.
- Check whether the application needs access to additional external or cluster services.
- Test an allowed destination and a denied destination separately. Do not rely only on a client command that appears to hang.
- Remember that the example catch-all rule covers IPv4 (`0.0.0.0/0`). If the cluster and workloads use IPv6, verify the IPv6 policy requirements separately.

## Conclusion

EgressIP and EgressFirewall address different OpenShift egress requirements:

- **EgressIP** provides a predictable source IP address for selected namespace traffic leaving the cluster.
- **EgressFirewall** controls which external destinations pods in a namespace can access.

In my lab, I used an external HTTP service to observe the source IP before and after applying EgressIP. I also configured an EgressFirewall with DNS-name and CIDR-based Allow rules followed by a catch-all Deny rule, then tested permitted and denied destinations from a pod.

These exercises show how the two resources can be used to manage outbound traffic. Before applying similar configurations in production, validate the network prerequisites, required cluster destinations, and release-specific behaviour in your own environment.

## Suggested SEO details

**SEO title:** OpenShift EgressIP and EgressFirewall: Configuration and Practical Examples

**Meta description:** Learn how to configure OpenShift EgressIP and EgressFirewall with YAML examples, node and namespace labels, source IP verification, outbound traffic rules, connectivity tests, and troubleshooting tips.

**Suggested tags:** OpenShift, Kubernetes, EgressIP, EgressFirewall, OVN-Kubernetes, OpenShift Networking, Kubernetes Networking, Network Security, Container Networking, DevOps
