# Expose OpenShift Applications with Gateway API

## Introduction

This article documents my hands-on setup for exposing an application through the OpenShift Gateway API. It follows the request from DNS resolution to a Gateway listener, across an HTTPRoute, and into an application Service.

The lab uses a Gateway in the `openshift-ingress` namespace and an HTTPRoute in the `demo-100` application namespace. A namespace label controls which routes may attach to the Gateway. The examples use the lab domain `j2c-lab.intern` and the observed Gateway address `172.16.200.67`; replace these values with the values from your cluster.

This lab is available through [PocketInfra](https://www.pocketinfra.com). The command output below records hands-on work. Validate environment-specific values before running the optional MetalLB and HTTPS examples.

> **Scope:** The core example documents an HTTP Gateway and route. The backend Service port and the optional MetalLB address-pool configuration need to be checked against the target cluster.

## What this lab demonstrates

- Creating and inspecting a GatewayClass and Gateway.
- Restricting route attachment with a namespace label selector.
- Attaching an HTTPRoute across namespaces.
- Routing requests by hostname and path to an application Service.
- Verifying resource status, DNS resolution, and application access.
- Optional extensions for MetalLB address-pool selection, a second Gateway, and TLS termination.

## Prerequisites

- An OpenShift cluster version that supports the Gateway API implementation described in the [OpenShift 4.22 Gateway API documentation](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/html/ingress_and_load_balancing/configuring-gateway-api). Check the documentation for your installed cluster version.
- The OpenShift CLI (`oc`) installed and connected to the intended cluster.
- Cluster-admin permissions to create the GatewayClass and resources in `openshift-ingress`.
- A load balancer controller, such as MetalLB, configured for an on-premises cluster.
- A DNS record that maps the application hostname to the Gateway address. On-premises environments might require this record to be configured manually.
- A target application Service in the namespace where the HTTPRoute will be created.
- For the HTTPS example, a TLS Secret in the Gateway namespace with a certificate valid for the listener hostname.

## Architecture and component roles

![Colorful isometric architecture diagram showing the OpenShift Gateway API request flow from client through DNS, Gateway, HTTPRoute, Service, and Pod](assets/pocketinfra-gateway-architecture.svg)

The request path uses several resources, each with a distinct role:

| Component | Role in this lab |
|---|---|
| GatewayClass | Selects the Gateway API controller. The OpenShift Ingress Operator recognizes the controller name used in this guide and manages the Gateway API components. |
| Gateway | Defines the network listener, hostname, protocol, port, and which namespaces may attach routes. This Gateway is placed in `openshift-ingress`. |
| Namespace label | Marks trusted application namespaces. The Gateway listener selector permits routes from namespaces labelled `gateway-access=true`. |
| HTTPRoute | Defines the application hostname, path match, parent Gateway, and backend Service. The route resides in `demo-100`. |
| Service | Provides the in-cluster endpoint named by the HTTPRoute backend reference. The route's port must match a Service port. |
| Load balancer and DNS | The load balancer provides the Gateway address; DNS maps the application hostname to that address. For an on-premises lab, MetalLB can provide the address, while DNS records are configured for the environment. |

### Request and control flow

1. The client resolves `test.j2c-lab.intern` to the Gateway address.
2. The client sends an HTTP request to the Gateway address on port 80.
3. The Gateway listener accepts requests for the matching hostname.
4. The HTTPRoute attaches to the Gateway because its namespace satisfies the listener's label selector.
5. The route matches the hostname and path, then forwards the request to the `httpd` Service on the configured port.
6. The Service sends traffic to its application endpoints.

The GatewayClass and Ingress Operator configure the controller. The Gateway and HTTPRoute then express the platform and application routing configuration. DNS and the load balancer provide the network path into the cluster.

## 1. Configure wildcard DNS

For this lab, the wildcard record points to the address observed for the Gateway:

~~~~text
*.j2c-lab.intern  172.16.200.67
~~~~

Check name resolution:

~~~~console
$ nslookup demo.j2c-lab.intern
~~~~

The answer should resolve to the Gateway address. In an on-premises environment, configure the DNS record in your DNS service if the cluster does not manage it.

**Why this matters:** The Gateway listener and HTTPRoute handle traffic after it reaches the cluster. DNS makes the application hostname resolve to the Gateway's network address.

## 2. Create a test application

Create the application namespace, add the label required by the Gateway listener selector, and create the test application:

~~~~console
$ oc new-project demo-100
$ oc label namespace demo-100 gateway-access=true
$ oc new-app httpd
~~~~

- `oc new-project` creates and selects the application namespace.
- `oc label` marks the namespace as eligible for route attachment.
- `oc new-app` creates the test application resources.

Confirm the Service and its port before writing the HTTPRoute:

~~~~console
$ oc get services -n demo-100
~~~~

The route example uses a Service named `httpd` on port `8080`. **Verify the Service name and port in your cluster.** If they differ, adjust the backend reference to match the Service.

## 3. Create the GatewayClass

Create `gateway-class.yaml`:

~~~~yaml
apiVersion: gateway.networking.k8s.io/v1
kind: GatewayClass
metadata:
  name: external-gateway-class
spec:
  controllerName: openshift.io/gateway-controller/v1
~~~~

Apply the manifest and inspect the resource:

~~~~console
$ oc apply -f gateway-class.yaml
$ oc describe gatewayclass external-gateway-class
~~~~

The `GatewayClass` associates the Gateway resources in this lab with the OpenShift Gateway API controller. In the recorded hands-on output, the class was accepted:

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

Check that the class is accepted before continuing:

~~~~console
$ oc get gatewayclass external-gateway-class -o yaml
~~~~

The cited OpenShift documentation requires the `controllerName` value shown in this manifest for the Ingress Operator to manage the Gateway API resources.

## 4. Create the Gateway

Create `gateway.yaml`:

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

The Gateway listener accepts HTTP traffic for hostnames under `*.j2c-lab.intern`. Its namespace selector permits HTTPRoutes only from namespaces carrying the `gateway-access=true` label. This selector is what allows the route in `demo-100` to attach to a Gateway in `openshift-ingress`.

Apply the manifest and inspect the Gateway:

~~~~console
$ oc apply -f gateway.yaml
$ oc get gateway -A
$ oc describe gateway project-marvel -n openshift-ingress
~~~~

My recorded output showed the Gateway assigned the address `172.16.200.67` and programmed:

~~~~text
NAMESPACE           NAME             CLASS                    ADDRESS         PROGRAMMED   AGE
openshift-ingress   project-marvel   external-gateway-class   172.16.200.67   True         4m43s
~~~~

Inspect the stored configuration if you need to compare it with the manifest:

~~~~console
$ oc get gateway project-marvel -o yaml -n openshift-ingress
~~~~

**Verification:** Confirm that the Gateway reports an address and that its `Programmed` condition is `True`. Address assignment depends on the cluster's load-balancer setup.

## 5. Create the HTTPRoute

Create `httproute.yaml` in the `demo-100` namespace:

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

The parent reference points to the Gateway in `openshift-ingress`. The hostname and path match incoming requests, and the backend reference directs matching traffic to the Service in the route's namespace.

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

Test application access:

~~~~console
$ curl http://test.j2c-lab.intern
~~~~

**Expected outcome:** DNS resolves the hostname to the Gateway address, the request reaches the listener on port 80, and the route forwards it to the backend Service.

A successful `Accepted` condition confirms the route was accepted by its parent. A successful `ResolvedRefs` condition confirms that referenced resources were resolved. Neither condition alone verifies the full network path or application response.

## Optional extension: Select a MetalLB address pool

The following example adds the pool annotation through `spec.infrastructure.annotations`:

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

> **Needs environment verification:** This configuration was marked “Code not tested” in my notes. Confirm that the pool `project-marvel-pool` exists and that the Gateway implementation propagates the annotation to the Service in a way supported by your MetalLB installation. Inspect the resulting Service and Gateway address before relying on this configuration.

## Optional extension: Add another Gateway

The same GatewayClass can be referenced by another Gateway. This example uses the separate hostname suffix `*.j2c.intern`:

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

Save the manifest as `2-gateway.yaml` and apply it:

~~~~console
$ oc apply -f 2-gateway.yaml
$ oc get gateways -n openshift-ingress
~~~~

Configure DNS for the `j2c.intern` hostname to resolve to the address assigned to this Gateway.

## Optional extension: Add an HTTPS listener

This example adds an HTTPS listener with TLS termination:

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

Before applying this Gateway configuration, create the `j2c-lab-tls` Secret in `openshift-ingress`. It must contain a certificate valid for the listener hostname and meet the requirements of your OpenShift version.

Verify that the Secret exists:

~~~~console
$ oc get secret j2c-lab-tls -n openshift-ingress
~~~~

## Troubleshooting

| Symptom | Checks |
|---|---|
| GatewayClass is not accepted | Confirm the controller name is exactly `openshift.io/gateway-controller/v1`; inspect the GatewayClass status conditions and Ingress Operator health. |
| Gateway has no address or is not programmed | Check the Gateway status and the load-balancer controller. On-premises Gateway address assignment requires a working load balancer. |
| HTTPRoute is not accepted | Confirm the route references the right Gateway name and namespace, the Gateway listener hostname covers the route hostname, and the route namespace has the `gateway-access=true` label. |
| References are unresolved | Verify that the backend Service exists in `demo-100` and that its name and port match the HTTPRoute. |
| Hostname does not resolve | Check the wildcard DNS record and compare its target with the address shown by `oc get gateway -A`. |
| Route is accepted but requests fail | Check DNS, the Gateway address, Service endpoints, and application health individually. |
| HTTPS listener is not ready | Confirm the TLS Secret exists in `openshift-ingress`, has the required certificate and key, and covers the requested hostname. |

Useful status checks:

~~~~console
$ oc get gatewayclass external-gateway-class -o yaml
$ oc get gateway project-marvel -n openshift-ingress -o yaml
$ oc get httproute myapp-route -n demo-100 -o yaml
$ oc get service httpd -n demo-100
$ oc get endpoints httpd -n demo-100
~~~~

## Best practices

- Use a namespace label selector to limit which teams or applications can attach routes to a Gateway.
- Keep listener hostnames aligned with the hostnames used by attached HTTPRoutes.
- Confirm the backend Service name and port from the live cluster instead of assuming them.
- Check GatewayClass, Gateway, and HTTPRoute status conditions at each stage before troubleshooting later stages.
- Keep optional infrastructure configuration, such as MetalLB pool selection, aligned with the cluster's load-balancer implementation.
- Store TLS material in a Secret in the Gateway namespace and verify the certificate covers the listener hostname.
- Test DNS resolution and application access after resource status checks; they validate different parts of the request path.

## Conclusion

This hands-on lab shows how OpenShift Gateway API separates platform-level gateway configuration from application-level routing. The GatewayClass selects the controller, the Gateway defines the listener and allowed route namespaces, and the HTTPRoute maps a hostname and path to a Service. In my lab, the Gateway and HTTPRoute reported accepted status and the Gateway received an address. Confirm the backend port, DNS, load-balancer behavior, and TLS prerequisites in the target cluster before using the optional extensions.

## Suggested tags

OpenShift, Kubernetes, Gateway API, OpenShift Networking, HTTPRoute, MetalLB, TLS

## SEO description

Learn how to expose an OpenShift application with Gateway API. Configure a GatewayClass, a namespace-restricted Gateway, and an HTTPRoute, then verify DNS, backend routing, MetalLB, and TLS prerequisites.
