## Access the Application through dedicated Ingress/route
### GatewayClass
### Gateway
### Http/s Route

https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/html/ingress_and_load_balancing/configuring-gateway-api?utm_source=chatgpt.com#understand-gateway-api_ingress-controller-dnsmgt

**Note: Configure WildCard DNS for the Gateway IP**

```
*.j2c-lab.intern  172.16.200.67

$ nslookup demo.j2c-lab.intern  
```
### Create a test application on the demo-100 NS

```
$ oc new-project demo-100
$ oc label namespace demo-100 gateway-access=true
$ oc new-app httpd

```

### Create a Dedicated GatewayClass 

```
$cat gateway-class.yaml


apiVersion: gateway.networking.k8s.io/v1
kind: GatewayClass
metadata:
  name: external-gateway-class
spec:
  controllerName: openshift.io/gateway-controller/v1
```
```
root@terminal:~/gateway# oc describe  gatewayclasses.gateway.networking.k8s.io/external-gateway-class
Name:         external-gateway-class
Namespace:    
Labels:       <none>
Annotations:  <none>
API Version:  gateway.networking.k8s.io/v1
Kind:         GatewayClass
Metadata:
  Creation Timestamp:  2026-10-30T15:37:06Z
  Generation:          1
  Resource Version:    64843057
  UID:                 45cffee1-9a0e-4c68-8982-2382524a2dfe
Spec:
  Controller Name:  openshift.io/gateway-controller/v1
Status:
  Conditions:
    Last Transition Time:  2026-10-30T15:37:08Z
    Message:               Handled by Istio controller
    Observed Generation:   1
    Reason:                Accepted
    Status:                True
    Type:                  Accepted
Events:                    <none>
root@terminal:~/gateway# 
```

### Create dedicated project gateway

```
$ cat gateway.yaml


apiVersion: gateway.networking.k8s.io/v1
kind: Gateway
metadata:
  name: project-marvel
  namespace: openshift-ingress
spec:
  gatewayClassName: external-gateway-class
  listeners:
    - name: http
      hostname: "*.j2c-lab.intern"
      port: 80
      protocol: HTTP
      allowedRoutes:
        namespaces:
          from: Selector
          selector:
            matchLabels:
              gateway-access: "true"
```

```
root@terminal:~/gateway# oc get gateway -A
NAMESPACE           NAME             CLASS                    ADDRESS         PROGRAMMED   AGE
openshift-ingress   project-marvel   external-gateway-class   172.16.200.67   True         4m43s
root@terminal:~/gateway#


root@terminal:~/gateway# oc get   gateway/project-marvel -oyaml  -n openshift-ingress
apiVersion: gateway.networking.k8s.io/v1
kind: Gateway
metadata:
  annotations:
    kubectl.kubernetes.io/last-applied-configuration: |
      {"apiVersion":"gateway.networking.k8s.io/v1","kind":"Gateway","metadata":{"annotations":{},"name":"project-marvel","namespace":"openshift-ingress"},"spec":{"gatewayClassName":"external-gateway-class","listeners":[{"allowedRoutes":{"namespaces":{"from":"Selector","selector":{"matchLabels":{"gateway-access":"true"}}}},"hostname":"*.j2c-lab.intern","name":"http","port":80,"protocol":"HTTP"}]}}
  creationTimestamp: "2026-10-30T15:41:32Z"
  generation: 1
  labels:
    istio.io/rev: openshift-gateway
  name: project-marvel
  namespace: openshift-ingress
  resourceVersion: "64845984"
  uid: ce59cf45-3695-469e-953b-5680bc3206a8
spec:
  gatewayClassName: external-gateway-class
  listeners:
  - allowedRoutes:
      namespaces:
        from: Selector
        selector:
          matchLabels:
            gateway-access: "true"
    hostname: '*.j2c-lab.intern'
    name: http
    port: 80
    protocol: HTTP
```


```
$cat httproute.yaml


apiVersion: gateway.networking.k8s.io/v1
kind: HTTPRoute
metadata:
  name: myapp-route
  namespace: demo-100
spec:
  parentRefs:
    - name: project-marvel
      namespace: openshift-ingress
  hostnames:
    - test.j2c-lab.intern
  rules:
    - matches:
        - path:
            type: PathPrefix
            value: /
      backendRefs:
        - name: httpd
          port: 8080


```

```
root@terminal:~/gateway# oc get httproutes.gateway.networking.k8s.io 
NAME          HOSTNAMES                 AGE
myapp-route   ["test.j2c-lab.intern"]   94s


root@terminal:~/gateway# oc describe httproutes.gateway.networking.k8s.io 
Name:         myapp-route
Namespace:    demo-100
Labels:       <none>
Annotations:  <none>
API Version:  gateway.networking.k8s.io/v1
Kind:         HTTPRoute
Metadata:
  Creation Timestamp:  2026-10-30T16:16:08Z
  Generation:          1
  Resource Version:    64866744
  UID:                 146aba65-4651-4e01-91c2-0e5de10cf002
Spec:
  Hostnames:
    test.j2c-lab.intern
  Parent Refs:
    Group:      gateway.networking.k8s.io
    Kind:       Gateway
    Name:       project-marvel
    Namespace:  openshift-ingress
  Rules:
    Backend Refs:
      Group:   
      Kind:    Service
      Name:    httpd
      Port:    8080
      Weight:  1
    Matches:
      Path:
        Type:   PathPrefix
        Value:  /
Status:
  Parents:
    Conditions:
      Last Transition Time:  2026-10-30T16:16:08Z
      Message:               Route was valid
      Observed Generation:   1
      Reason:                Accepted
      Status:                True
      Type:                  Accepted
      Last Transition Time:  2026-10-30T16:16:08Z
      Message:               All references resolved
      Observed Generation:   1
      Reason:                ResolvedRefs
      Status:                True
      Type:                  ResolvedRefs
    Controller Name:         openshift.io/gateway-controller/v1
    Parent Ref:
      Group:      gateway.networking.k8s.io
      Kind:       Gateway
      Name:       project-marvel
      Namespace:  openshift-ingress
Events:           <none>
root@terminal:~/gateway# 
```

```
$ curl test.j2c-lab.intern
```

**Note: Code not tested**

### Advance Ip address from MetalLB
```
apiVersion: gateway.networking.k8s.io/v1
kind: Gateway
metadata:
  name: project-marvel
  namespace: openshift-ingress
spec:
  gatewayClassName: external-gateway-class

  infrastructure:
    annotations:
      metallb.io/address-pool: project-marvel-pool

  listeners:
    - name: http
      hostname: "*.j2c-lab.intern"
      port: 80
      protocol: HTTP
      allowedRoutes:
        namespaces:
          from: Selector
          selector:
            matchLabels:
              gateway-access: "true"

```
### Common GatewayClass but different gateway for other NS


```
root@terminal:~/gateway# cat 2-gateway.yaml 
apiVersion: gateway.networking.k8s.io/v1
kind: Gateway
metadata:
  name: project-galaxy
  namespace: openshift-ingress
spec:
  gatewayClassName: external-gateway-class
  listeners:
    - name: http
      hostname: "*.j2c.intern"
      port: 80
      protocol: HTTP
      allowedRoutes:
        namespaces:
          from: Selector
          selector:
            matchLabels:
              gateway-access: "true"
root@terminal:~/gateway# 
```

### HttpRoute and HttpsRoute


```
apiVersion: gateway.networking.k8s.io/v1
kind: Gateway
metadata:
  name: project-marvel
  namespace: openshift-ingress
spec:
  gatewayClassName: external-gateway-class

  listeners:
    - name: http
      hostname: "*.j2c-lab.intern"
      port: 80
      protocol: HTTP
      allowedRoutes:
        namespaces:
          from: Selector
          selector:
            matchLabels:
              gateway-access: "true"

    - name: https
      hostname: "*.j2c-lab.intern"
      port: 443
      protocol: HTTPS
      tls:
        mode: Terminate
        certificateRefs:
          - kind: Secret
            name: j2c-lab-tls
      allowedRoutes:
        namespaces:
          from: Selector
          selector:
            matchLabels:
              gateway-access: "true"
```




