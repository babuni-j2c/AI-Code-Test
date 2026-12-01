# Configure OpenShift Gateway API for Application Traffic

## Introduction

This guide documents my hands-on setup of dedicated OpenShift Gateway API resources to expose an application through an HTTP gateway. It covers a GatewayClass, a Gateway in the openshift-ingress namespace, cross-namespace route access, and an HTTPRoute in an application namespace. It also includes examples for MetalLB address-pool selection, a second Gateway, and HTTPS.

The examples use the lab domain j2c-lab.intern and gateway IP 172.16.200.67. Replace these values with those from your environment.

> **Verification note:** I recorded the GatewayClass, Gateway, and HTTPRoute outputs below during hands-on work. I have not tested every example in this article. In particular, validate the MetalLB annotation and backend Service port against your cluster before relying on those examples.

## A hands-on lab for PocketInfra customers

This OpenShift Gateway API lab is ready to use on [PocketInfra](https://www.pocketinfra.com). It gives customers a practical environment to build and follow an end-to-end application traffic path, from DNS resolution through a Gateway and HTTPRoute to a backend Service.

### What learners practice

- Create and inspect a GatewayClass and Gateway.
- Allow application routes from a labelled namespace.
- Attach an HTTPRoute across namespaces and direct traffic to a Service.
- Check resource status and test application access with curl.
- Explore optional MetalLB address-pool and HTTPS listener configurations.

### Customer-facing highlights

The lab emphasizes practical OpenShift networking work: learners apply Kubernetes YAML, inspect live resource status, connect platform and application resources, and troubleshoot the request path. Its architecture also demonstrates how platform teams can provide a shared Gateway while application teams manage routes in their own namespaces.

**Suggested short description:**  
*Build hands-on OpenShift Gateway API skills in a PocketInfra lab. Configure a GatewayClass, expose an application through a cross-namespace HTTPRoute, and trace traffic from DNS to the backend Service.*

> The core HTTP exercise is documented with hands-on command output. The MetalLB address-pool example is marked for validation, and the HTTPS example requires a valid TLS Secret in the Gateway namespace. Confirm these optional configurations in the PocketInfra cluster profile before presenting them as included lab activities.

## Architecture design

The design separates platform-managed gateway infrastructure from application-owned routing resources:

- The OpenShift Ingress Operator manages the Gateway API controller after the GatewayClass is created.
- The Gateway is deployed in `openshift-ingress`. Its listener accepts HTTP traffic for the wildcard hostname.
- The `gateway-access=true` namespace label permits the Gateway to accept routes from selected application namespaces.
- The HTTPRoute is created in `demo-100` and sends matching requests to the `httpd` Service.
- For an on-premises cluster, MetalLB can provide the Gateway address. DNS must resolve the application hostname to that address.

```mermaid
flowchart LR
    Client[Client browser or curl]
    DNS[Wildcard DNS<br/>test.j2c-lab.intern]
    LB[MetalLB address<br/>172.16.200.67]
    GW[Gateway: project-marvel<br/>openshift-ingress<br/>HTTP listener :80]
    Route[HTTPRoute: myapp-route<br/>demo-100]
    Svc[Service: httpd<br/>port 8080]
    Pod[Application Pod]

    Client -->|1. Request hostname| DNS
    DNS -->|2. Resolves to Gateway address| LB
    Client -->|3. HTTP request| LB
    LB --> GW
    GW -->|4. Host and path match| Route
    Route -->|5. Forward to backend| Svc
    Svc --> Pod

    GC[GatewayClass: external-gateway-class]
    Operator[OpenShift Ingress Operator<br/>Gateway API controller]
    GC -. configures .-> Operator
    Operator -. manages .-> GW
    Label[Namespace label<br/>gateway-access=true]
    Label -. allows route attachment .-> GW
```

The GatewayClass and Ingress Operator establish the controller; they are part of the control plane configuration. DNS resolution, the Gateway listener, the HTTPRoute, and the backend Service carry the application request. The Gateway's namespace selector is the gate that allows the route in `demo-100` to attach.

**Traffic flow:** A client resolves `test.j2c-lab.intern` to the Gateway address, sends an HTTP request to port 80, and the Gateway selects the attached HTTPRoute by hostname and path. The route forwards the request to the `httpd` Service on its configured port, which routes it to an application Pod.

> **Address note:** The diagram uses the lab address recorded in the hands-on output. MetalLB pool selection is optional and remains subject to the verification note in that section.

## Prerequisites

- An OpenShift cluster with Gateway API support enabled.
- Cluster-admin access to create the GatewayClass and resources in openshift-ingress.
- The OpenShift CLI (oc) installed and authenticated to the target cluster.
- A configured load balancer controller for an on-premises cluster, such as MetalLB.
- A DNS record, or permission to configure one, that points the application hostname to the Gateway address.
- A target application Service in the namespace where the HTTPRoute will be created.

The OpenShift 4.22 documentation describes creating a GatewayClass to enable Gateway API for the Ingress Operator. Review the [Gateway API documentation](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/html/ingress_and_load_balancing/configuring-gateway-api) for version-specific requirements.

## 1. Configure wildcard DNS

For this lab, the wildcard DNS record points to the Gateway IP:

~~~~text
*.j2c-lab.intern  172.16.200.67
~~~~

Check name resolution:

~~~~console
$ nslookup demo.j2c-lab.intern
~~~~

The returned address should be the Gateway IP. On an on-premises cluster, configure DNS manually if your environment does not manage these records automatically.

## 2. Create a test application

Create the application namespace, label it so the Gateway can accept routes from it, and create the test application:

~~~~console
$ oc new-project demo-100
$ oc label namespace demo-100 gateway-access=true
$ oc new-app httpd
~~~~

Confirm the Service name and port before configuring the route:

~~~~console
$ oc get services -n demo-100
~~~~

The route example below uses Service httpd on port 8080. **Verify that this matches the Service created in your cluster.** If the Service has a different name or port, update the route accordingly.

## 3. Create a GatewayClass

Create gateway-class.yaml:

~~~~yaml
apiVersion: gateway.networking.k8s.io/v1
kind: GatewayClass
metadata:
  name: external-gateway-class
spec:
  controllerName: openshift.io/gateway-controller/v1
~~~~

Apply the resource and inspect its status:

~~~~console
$ oc apply -f gateway-class.yaml
$ oc describe gatewayclass external-gateway-class
~~~~

During my hands-on setup, the output included:

~~~~text
Name:         external-gateway-class
Namespace:
Labels:       <none>
Annotations:  <none>
API Version:  gateway.networking.k8s.io/v1
Kind:         GatewayClass
Spec:
  Controller Name:  openshift.io/gateway-controller/v1
Status:
  Conditions:
    Message:  Handled by Istio controller
    Reason:   Accepted
    Status:   True
    Type:     Accepted
~~~~

The controller name shown above is the value required by the OpenShift Ingress Operator in the cited OpenShift documentation.

## 4. Create a Gateway

Create gateway.yaml:

~~~~yaml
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
~~~~

The namespace selector allows routes only from namespaces labelled gateway-access=true. Apply the Gateway and check whether it has been programmed and assigned an address:

~~~~console
$ oc apply -f gateway.yaml
$ oc get gateway -A
~~~~

My recorded output showed the Gateway receiving 172.16.200.67:

~~~~text
NAMESPACE           NAME             CLASS                    ADDRESS         PROGRAMMED   AGE
openshift-ingress   project-marvel   external-gateway-class   172.16.200.67   True         4m43s
~~~~

To inspect the stored configuration:

~~~~console
$ oc get gateway project-marvel -o yaml -n openshift-ingress
~~~~

The observed object included the gatewayClassName, wildcard listener hostname, HTTP port 80, and namespace selector from the manifest.

## 5. Create an HTTPRoute

Create httproute.yaml in the application namespace:

~~~~yaml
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
~~~~

Apply the route and inspect its status:

~~~~console
$ oc apply -f httproute.yaml
$ oc get httproutes.gateway.networking.k8s.io -n demo-100
$ oc describe httproute myapp-route -n demo-100
~~~~

In my recorded output, the route was accepted and its references resolved:

~~~~text
Type:    Accepted
Status:  True
Reason:  Accepted
Message: Route was valid

Type:    ResolvedRefs
Status:  True
Reason:  ResolvedRefs
Message: All references resolved
~~~~

Test the hostname:

~~~~console
$ curl http://test.j2c-lab.intern
~~~~

**Expected outcome:** DNS resolves the hostname to the Gateway address, and the request reaches the application Service. A successful route status alone does not confirm that DNS, the backend Service port, and application response are all working.

## 6. Optional: Select a MetalLB address pool

The following Gateway example adds a MetalLB address-pool annotation through spec.infrastructure.annotations:

~~~~yaml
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
~~~~

> **Needs environment verification:** This example was marked “Code not tested” in my notes. Confirm that project-marvel-pool exists and that your MetalLB version and OpenShift Gateway implementation propagate and honor this annotation on the Gateway Service. Check the resulting Service and Gateway address before using this configuration.

## 7. Optional: Add another Gateway

A single GatewayClass can be referenced by multiple Gateway resources. This example creates a second Gateway named project-galaxy with a different hostname suffix:

~~~~yaml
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
~~~~

Save the manifest as 2-gateway.yaml and apply it:

~~~~console
$ oc apply -f 2-gateway.yaml
$ oc get gateways -n openshift-ingress
~~~~

Use a hostname suffix that resolves to the address assigned to this Gateway.

## 8. Optional: Configure HTTP and HTTPS listeners

This example adds an HTTPS listener using TLS termination:

~~~~yaml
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
~~~~

> **Prerequisite:** Create the j2c-lab-tls Secret in the Gateway namespace (openshift-ingress) with a certificate valid for the listener hostname. Confirm that the Secret type and certificate meet your OpenShift version's requirements before applying the Gateway.

## Troubleshooting

- **The Gateway has no address or is not programmed:** Check that the GatewayClass is accepted and that the on-premises load balancer controller is healthy. On-premises Gateway API address assignment depends on a configured load balancer.
- **The route is not accepted:** Confirm that the HTTPRoute references the correct Gateway name and namespace, and that the route namespace has the gateway-access=true label.
- **The route references are unresolved:** Confirm that the backend Service exists in demo-100 and that the route's backend name and port match the Service.
- **The hostname does not resolve:** Check the wildcard DNS record and verify that it points to the address shown by oc get gateway -A.
- **The route is accepted but requests fail:** Test DNS and the Gateway address separately, then check the Service endpoints and application health.
- **HTTPS does not come up:** Confirm that the j2c-lab-tls Secret exists in openshift-ingress, contains the correct certificate and key, and covers the requested hostname.

## Conclusion

This lab demonstrates a dedicated OpenShift Gateway API setup using one GatewayClass, a Gateway in openshift-ingress, and an HTTPRoute in an application namespace. The namespace label controls which application namespaces can attach routes. Validate the Service port, DNS, MetalLB pool behavior, and TLS Secret in your own cluster before using the optional examples.

## Suggested tags

OpenShift, Kubernetes, Gateway API, MetalLB, OpenShift Networking, HTTPRoute, TLS

## SEO description

Configure OpenShift Gateway API for application traffic with GatewayClass, Gateway, HTTPRoute, wildcard DNS, MetalLB, and TLS examples.
