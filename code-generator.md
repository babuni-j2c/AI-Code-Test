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
$ oc label node ns-test-worker-1 k8s.ovn.org/egress-assignable=""
$ oc label node ns-test-worker-2 k8s.ovn.org/egress-assignable=""
$ oc label node ns-test-worker-2 k8s.ovn.org/egress-assignable=""
```

## Creating the EgressIP Resource

The EgressIP custom resource defines the egress IP addresses and the namespaces that use the addresses. The
following example configures an egress IP address of 172.16.200.10 for all pods in namespaces with the label allow=external-db


```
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

## Labeling the Namespace

Label the target namespace to match the namespaceSelector field of the EgressIP resource:

```
$ oc label namespace project-name allow=external-db
```

All pods in the project-name namespace now use the 172.16.200.10 egress IP address as their source IP address when
sending traffic to external destinations.

## Verifying the EgressIP Resource Assignment

```
$ oc get egressip egress-external-db

NAME                 EGRESSIPS       ASSIGNED NODE      ASSIGNED EGRESSIPS
egress-external-db   172.16.200.10   ns-test-worker-1   172.16.200.10
```

**(Note: the egress Ip will available/assign only one node at a time. if that node got rebooted then the ip will move to other nodes)**


## Practical

-> Install and configure a httpd/db application on bastion or other node (curl 10.10.10.105:8080) and test the connectivity 


**Labeling the Namespace**
```
$ oc get nodes -l node-role.kubernetes.io/worker

$ oc label node ns-test-worker-1 k8s.ovn.org/egress-assignable=""
$ oc label node ns-test-worker-2 k8s.ovn.org/egress-assignable=""
$ oc label node ns-test-worker-3 k8s.ovn.org/egress-assignable=""
```

**Apply the EgressIP configuration**
```
$ vi egress-test.yaml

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

```
$ oc get egressips.k8s.ovn.org 
NAME                 EGRESSIPS       ASSIGNED NODE      ASSIGNED EGRESSIPS
egress-external-db   172.16.200.10   ns-test-worker-1   172.16.200.10
$

```
**Create & Label the Egress test project**
```
$ oc new-project egress-test

$ oc label project/egress-test allow=external-db
```

**Deploy the Application**

```
$ oc new-app --name db-client httpd

$ oc get po 
NAME                         READY   STATUS    RESTARTS   AGE
db-client-5685c658b8-hzj75   1/1     Running   0          20m
```




**Test the Application Connectivity**

**Before Egress applied**
```
$ oc rsh db-client-5685c658b8-hzj75  curl 10.10.10.105:8080

```

**Check the Application logs from the BastionHost or where the DB/Application is hosted**<br>

You can see the logs having the IP address is for your OpenShift Node Ip address where is your application is running on your current Node. The IP will get change if the pods recreated on any other node of the cluster.
```
[root@service ~]# podman logs -f d9989d28875a
172.16.200.160 - - [24/Dec/2026:16:42:36 +0000] "GET / HTTP/1.1" 200 85767 "-" "curl/7.61.1"
172.16.200.160 - - [24/Dec/2026:16:44:29 +0000] "GET / HTTP/1.1" 200 85767 "-" "curl/7.61.1"
172.16.200.160 - - [24/Dec/2026:17:03:19 +0000] "GET / HTTP/1.1" 200 85767 "-" "curl/7.61.1"

```
```
$ oc get po -owide 
NAME                         READY   STATUS    RESTARTS   AGE   IP             NODE               NOMINATED NODE   READINESS GATES
db-client-5685c658b8-hzj75   1/1     Running   0          25m   10.128.1.249   ns-test-master-0   <none>           <none>

$ oc get no -owide
NAME               STATUS   ROLES                         AGE    VERSION    INTERNAL-IP      EXTERNAL-IP   OS-IMAGE                                                KERNEL-VERSION                  CONTAINER-RUNTIME
ns-test-master-0   Ready    control-plane,master,worker   148d   v1.32.13   172.16.200.160   <none>        Red Hat Enterprise Linux CoreOS 9.6.20260715-0 (Plow)   5.14.0-570.128.1.el9_6.x86_64   cri-o://1.32.13-8.rhaos4.19.git2100f27.el9
ns-test-worker-1   Ready    worker                        148d   v1.32.13   172.16.200.161   <none>        Red Hat Enterprise Linux CoreOS 9.6.20260715-0 (Plow)   5.14.0-570.128.1.el9_6.x86_64   cri-o://1.32.13-8.rhaos4.19.git2100f27.el9
$ 
```
**After Egress applied**
```
$ oc rsh db-client-5685c658b8-hzj75  curl 10.10.10.105:8080
```
```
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

```
$oc apply -f egress-firewall.yaml
egressfirewall.k8s.ovn.org/default created

$ oc get egressfirewall -n egress-test
NAME EGRESSFIREWALL STATUS
default EgressFirewall Rules applied
```

```
$ oc describe  egressfirewalls.k8s.ovn.org 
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
**Note:**<br>

If your egress firewall includes a deny rule for the 0.0.0.0/0 address range, then the rule blocks access to all
unmatched traffic, including the OpenShift API servers. You must add allow rules for the OpenShift API server
endpoints to maintain the necessary cluster communication.


## Test the connectivity 
```
$ oc project egress-test
```


```
$ oc rsh db-client-5685c658b8-4kfnz 

sh-4.4$ curl -v telnet://google.com:443
* Rebuilt URL to: telnet://google.com:443/
*   Trying 142.250.145.102...
* TCP_NODELAY set
* Connected to google.com (142.250.145.102) port 443 (#0)

^C
```
```
sh-4.4$ curl -v telnet://pocketinfra.com:443
* Rebuilt URL to: telnet://pocketinfra.com:443/
*   Trying 104.21.20.71...
* TCP_NODELAY set
* Connected to pocketinfra.com (104.21.20.71) port 443 (#0)

^C
```
```
sh-4.4$ curl -v telnet://redhat.com:443
* Rebuilt URL to: telnet://redhat.com:443/
*   Trying 52.200.142.250...
* TCP_NODELAY set



^C
sh-4.4$ 
```


