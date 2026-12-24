## OpenShift Egress Networking
**-> Egress IP**
**-> Egress Route**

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
