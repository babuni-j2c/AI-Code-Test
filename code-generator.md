## OpenShift Egress Networking
**-> Egress IP** <br>
**-> Egress Firewall** <br>


## Egress IP
## Controlling Source IP Addresses for External Access with an EgressIP Resource

In enterprise environments, external services such as legacy databases or third-party APIs
often enforce strict firewall rules that allow connections only from specific, known IP addresses. When multiple pods
across different nodes need to access these services, it becomes critical to ensure that traffic originates from a
consistent source IP address for security and compliance.<br>

Red Hat OpenShift addresses this challenge with the EgressIP resource, which assigns a dedicated source IP address
to egress traffic from specific namespaces. This capability enables organizations to satisfy external firewall
requirements while maintaining the flexibility and scalability of a dynamic container platform.

## Configuring Egress IP Addresses

To configure an egress IP address, label eligible nodes, create the EgressIP resource, and label the target namespace.

```
$ oc label node worker01 k8s.ovn.org/egress-assignable=""
$ oc label node worker02 k8s.ovn.org/egress-assignable=""
$ oc label node worker03 k8s.ovn.org/egress-assignable=""
```

## Creating the EgressIP Resource

The EgressIP custom resource defines the egress IP addresses and the namespaces that use the addresses. The
following example configures an egress IP address of 10.0.1.100 for all pods in namespaces with the label egress=external-db


```
apiVersion: k8s.ovn.org/v1
kind: EgressIP
metadata:
  name: egress-external-db
spec:
  egressIPs:
  - 10.0.1.100
  namespaceSelector:
    matchLabels:
      egress: external-db
```

## Labeling the Namespace

Label the target namespace to match the namespaceSelector field of the EgressIP resource:

```
$ oc label namespace project-name egress=external-db
```

All pods in the project-name namespace now use the 10.0.1.100 egress IP address as their source IP address when
sending traffic to external destinations.

## Verifying the EgressIP Resource Assignment

```
$ oc get egressip egress-external-db

NAME EGRESSIPS ASSIGNED NODE ASSIGNED EGRESSIPS
egress-external-db 10.0.1.100 worker01 10.0.1.100
```


## Pratical

https://github.com/babuni-j2c/RH-OpenShift/blob/main/OpenShift/OCP-Egress-configuration.md

-> Install and configure a httpd application on bastion or other node (curl 10.10.10.105:8080)


```
$ oc get nodes -l node-role.kubernetes.io/worker

$ oc label node worker01 k8s.ovn.org/egress-assignable=""
$ oc label node worker02 k8s.ovn.org/egress-assignable=""
$ oc label node worker03 k8s.ovn.org/egress-assignable=""
```

```
$ oc new-project egress-test

$ oc lable project egress-connection egress-connection=allow
```

```
$ vi egress-test.yaml

apiVersion: k8s.ovn.org/v1
kind: EgressIP
metadata:
  name: egressips-prod
spec:
  egressIPs:
  - 10.10.10.125
  namespaceSelector:
    matchLabels:
      egress-connection: allow
```

```
[root@service egress-test]# oc get egressips
NAME          EGRESSIPS    ASSIGNED NODE   ASSIGNED EGRESSIPS
egress-test   10.10.10.125   sno-worker-0    10.10.10.12

[root@service egress-test]# oc get egressips
NAME          EGRESSIPS    ASSIGNED NODE   ASSIGNED EGRESSIPS
egress-test   10.10.10.12   sno-worker-1    10.10.10.12
```

```
$ oc rsh po
$ curl 10.10.10.105:8080

$ oc exec -it db-client -- curl -s http://10.10.10.105:8080

Source IP: 10.10.10.125 [Egress IP]
```

```
 $ cat /var/log/httpd/access_log [from bastion host]

[root@lb httpd]# cat access_log
10.91.2.100 - - [22/Jul/2024:10:57:14 +0200] "GET / HTTP/1.1" 200 50 "-" "curl/7.76.1"
10.91.2.21 - - [22/Jul/2024:10:59:16 +0200] "GET / HTTP/1.1" 200 50 "-" "curl/7.61.1"
10.91.2.21 - - [22/Jul/2024:11:13:10 +0200] "GET / HTTP/1.1" 200 50 "-" "curl/7.61.1"
10.91.2.21 - - [22/Jul/2024:11:20:49 +0200] "GET / HTTP/1.1" 200 50 "-" "curl/7.61.1"
10.91.2.21 - - [22/Jul/2024:11:21:00 +0200] "GET / HTTP/1.1" 200 50 "-" "curl/7.61.1"
10.91.2.99 - - [22/Jul/2024:11:21:40 +0200] "GET / HTTP/1.1" 200 50 "-" "curl/7.61.1"
10.91.2.99 - - [22/Jul/2024:11:29:20 +0200] "GET / HTTP/1.1" 200 50 "-" "curl/7.61.1"
10.91.2.99 - - [22/Jul/2024:11:29:36 +0200] "GET / HTTP/1.1" 200 50 "-" "curl/7.61.1"
10.91.2.99 - - [22/Jul/2024:11:47:12 +0200] "GET / HTTP/1.1" 200 50 "-" "curl/7.61.1"

```


## Egress Firewall

## Controlling Pod Egress by Using the EgressFirewall Resource
Restrict outbound traffic from projects, based on project DNS names or CIDR blocks, by using the
EgressFirewall resources.<BR>

Security in a multitenant RHOCP cluster requires strict controls over network traffic. Standard Kubernetes network
policies primarily control traffic between pods in the cluster. However, you must also manage outbound traffic that
leaves the cluster. Organizations often run applications in cluster namespaces that must not connect to the public
internet, to prevent data exfiltration. You can restrict this outbound traffic by using the EgressFirewall resource.

## The EgressFirewall Resource

The OVN-Kubernetes CNI plug-in in RHOCP provides the EgressFirewall resource. The EgressFirewall custom
resource (CR) restricts outbound traffic that leaves the OpenShift cluster at the project, or namespace, level. You can
use an egress firewall to limit the external hosts that some or all pods can access from within a project.

## Key Constraints of Egress Firewalls

- You cannot create multiple egress firewalls in one namespace; if you need to change rules, you must edit the existing default object.<br>
- **The name of the EgressFirewall object must be default.** <br>
- The rules for the default egress firewall apply to all pods within the specified namespace.<br>
- You can define a maximum of 8,000 rules in a single EgressFirewall object.<br>
- Egress firewall rules do not govern traffic that passes through OpenShift Routers.<br>
- Users with permission to create a route CR object can potentially bypass egress firewall rules if the route points to a forbidden destination.<br>

```
apiVersion: k8s.ovn.org/v1
kind: EgressFirewall
metadata:
  name: default
  namespace: egress-firewall-test
spec:
  egress:
  - type: Allow
    to:
      dnsName: api.example.com
  - type: Allow
    to:
      dnsName: google.com
  - type: Deny
    to:
      cidrSelector: 0.0.0.0/0
```

```
$oc apply -f egress-firewall.yaml
egressfirewall.k8s.ovn.org/default created

$ oc get egressfirewall -n example-app
NAME EGRESSFIREWALL STATUS
default EgressFirewall Rules applied
```

```
$ oc describe egressfirewall -n example-app

Name: default
Namespace: example-app
Labels: <none>
Annotations: <none>
API Version: k8s.ovn.org/v1
Kind: EgressFirewall
Metadata:
Creation Timestamp: 2026-05-08T20:16:27Z
Generation: 1
Resource Version: 1345202
UID: 853799e6-829b-4adf-b762-30f5b51081a1
Spec:
Egress:
To:
Dns Name: api.example.com
Type: Allow
To:
Dns Name: google.com
Type: Allow
To:
Cidr Selector: 0.0.0.0/0
Type: Deny
Status:
Messages:
master01: EgressFirewall Rules applied
master02: EgressFirewall Rules applied
master03: EgressFirewall Rules applied
Status: EgressFirewall Rules applied
Events: <none>
```
**Note:**<br>

If your egress firewall includes a deny rule for the 0.0.0.0/0 address range, then the rule blocks access to all
unmatched traffic, including the OpenShift API servers. You must add allow rules for the OpenShift API server
endpoints to maintain the necessary cluster communication.


## Test the connectivity 
```
$ oc new-project egress-firewall-test
$ oc apply -f the egress-firewall.yaml

$ oc new-app nginx

$ oc rsh nginx-po
  - curl -v telnet://google.com:443 [connected]

$ oc exec -it -n egress-firewall-test nginx -- curl --connect-timeout 5 redhat.com [not connected]
```

