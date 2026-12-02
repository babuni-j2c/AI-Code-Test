# Expose OpenShift Applications Through a Dedicated Gateway and Custom Domain

## Introduction

This hands-on guide shows how to publish an OpenShift application through a dedicated Gateway API Gateway and a custom hostname. It uses MetalLB to provide a Gateway address and a DNS wildcard for application hostnames.

The example uses a Gateway named `project-marvel` in `openshift-ingress`, an application namespace named `project-marvel`, and an HTTPRoute named `myapp-route`. The test hostname is `test-app.lab-ocp5.pocketinfra.com`, and the observed Gateway address is `172.16.200.10`.

This approach gives the application a custom hostname and a dedicated Gateway address instead of using the cluster's default application hostname. The Gateway API controller and resources are still managed through OpenShift's Ingress Operator.

## About PocketInfra

PocketInfra is a small startup offering hands-on infrastructure lab experiences. The OpenShift Gateway API workflow in this article can be practiced in the PocketInfra lab, from configuring a custom DNS name and MetalLB address to routing a request through a Gateway and HTTPRoute to an application Service.

Explore PocketInfra at [www.pocketinfra.com](https://www.pocketinfra.com).

> **Hands-on note:** The outputs below are from the lab run. One captured Gateway output has a mismatch in the MetalLB pool annotation spelling. That inconsistency is called out below and should be checked against the live object before reusing the configuration.

## Hostname patterns in this lab

| Use | Example |
|---|---|
| Existing OpenShift default application domain | `*.apps.ocp-ns-test.pocketinfra.com` |
| Custom wildcard domain for multiple applications | `*.lab-ocp5.pocketinfra.com` |
| Example application hostname under the wildcard | `hospital.lab-ocp5.pocketinfra.com` |
| Example dedicated hostname for one application | `bank-app.pocketinfra.com` |

The procedure below configures the custom wildcard domain and the `test-app.lab-ocp5.pocketinfra.com` hostname. The hospital and bank hostnames illustrate naming patterns; they are not separately configured in this procedure.

## Prerequisites

- An OpenShift version that supports the Gateway API resources and controller used in this guide. Check the [OpenShift Gateway API documentation](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/html/ingress_and_load_balancing/configuring-gateway-api) for requirements specific to your cluster version.
- The OpenShift CLI (`oc`) installed and connected to the intended cluster.
- Cluster-admin permissions for the GatewayClass and resources in `openshift-ingress`.
- MetalLB installed and configured with an IPAddressPool that includes an unused address for the Gateway.
- An L2Advertisement configured to advertise the selected IPAddressPool in the lab network.
- A DNS server or service, such as dnsmasq or OPNsense, where you can configure the wildcard record.
- Permission to create the application namespace, label it, and deploy an application.
- `curl` and `nslookup` available for client-side checks.

> **Address planning:** Confirm that `172.16.200.10` is reserved for this lab, is not already in use, and is included in the intended MetalLB pool.

## Architecture and connection flow

The diagram below separates control-plane configuration from the external network and application request path.

```mermaid
flowchart LR
  subgraph ControlPlane["OpenShift control plane"]
    GC["GatewayClass<br/>external-gateway-class"]
    IO["Ingress Operator<br/>Gateway API controller"]
    GW["Gateway<br/>project-marvel<br/>openshift-ingress"]
    GC -->|"selects controller"| IO
    IO -.->|"manages Gateway API"| GW
  end

  subgraph MetalLB["MetalLB address advertisement"]
    Pool["IPAddressPool<br/>ipaddresspool-gateway<br/>172.16.200.10/32"]
    L2["L2Advertisement<br/>advertises selected pool"]
    VIP["Gateway Service VIP<br/>172.16.200.10"]
    Pool -->|"allocates address"| VIP
    L2 -->|"announces address"| VIP
  end

  subgraph AppNamespace["Application namespace: project-marvel"]
    Label["Namespace label<br/>gateway-access=true"]
    Route["HTTPRoute<br/>myapp-route"]
    Svc["Service<br/>test-httpd :8080"]
    Pod["Application Pod(s)"]
    Label -.->|"allows route attachment"| GW
    Route -->|"backendRef"| Svc
    Svc --> Pod
  end

  Client["External client"]
  DNS["Wildcard DNS<br/>test-app.lab-ocp5.pocketinfra.com"]
  Client -->|"DNS lookup"| DNS
  DNS -->|"A record: 172.16.200.10"| Client
  Client -->|"HTTP :80"| VIP
  VIP --> GW
  GW -->|"hostname + path match"| Route

  classDef client fill:#DDF7F4,stroke:#1CA6A0,color:#153B43,stroke-width:2px;
  classDef dns fill:#FFF2CF,stroke:#D8A544,color:#523F1C,stroke-width:2px;
  classDef platform fill:#E8E2FF,stroke:#8871D5,color:#35295C,stroke-width:2px;
  classDef network fill:#E2F3FF,stroke:#4D9BD0,color:#183E59,stroke-width:2px;
  classDef app fill:#FFE8D6,stroke:#DE8950,color:#56351F,stroke-width:2px;
  class Client client;
  class DNS dns;
  class GC,IO,GW platform;
  class Pool,L2,VIP network;
  class Label,Route,Svc,Pod app;
```

The animated isometric view shows the same path with moving traffic markers. Open the [editable Draw.io source](assets/openshift-gateway-network-flow.drawio) to adjust the diagram; the animated preview is included below.

![Animated isometric diagram showing DNS resolution, MetalLB address allocation, Gateway listener, HTTPRoute, Service, and application traffic flow](assets/pocketinfra-gateway-architecture.svg)

### What each component does

- **GatewayClass:** Selects the Gateway API controller. In this example, the OpenShift-specific controller name is `openshift.io/gateway-controller/v1`.
- **OpenShift Ingress Operator:** Manages the Gateway API controller and related OpenShift Gateway resources.
- **IPAddressPool:** Defines which IP addresses MetalLB can assign. The recorded pool contains `172.16.200.10/32`.
- **L2Advertisement:** Associates the pool with MetalLB Layer 2 advertisement so the assigned address can be announced on the network.
- **Gateway:** Defines the listener hostname, protocol, port, and route attachment policy. Here it listens for HTTP on port 80 in `openshift-ingress`.
- **Namespace label:** Marks the application namespace as eligible for route attachment. The listener selector matches `gateway-access=true`.
- **HTTPRoute:** Matches the application hostname and path, attaches to the Gateway, and forwards matching requests to the backend Service.
- **Service:** Provides the in-cluster endpoint for the application. The HTTPRoute references Service `test-httpd` on port `8080`.

### Request flow

1. The client resolves `test-app.lab-ocp5.pocketinfra.com` through DNS.
2. DNS returns the Gateway address, `172.16.200.10`.
3. MetalLB allocates the address from the selected pool and advertises it through the configured L2Advertisement.
4. The client sends HTTP traffic to the Gateway address on port 80.
5. The Gateway listener accepts the hostname. The namespace selector allows the HTTPRoute in `project-marvel` to attach.
6. The HTTPRoute matches the request path and forwards it to `test-httpd:8080`.
7. The Service directs traffic to its application endpoints.

## 1. Configure and verify wildcard DNS

Create a wildcard DNS A record for the custom application domain:

~~~~dns
*.lab-ocp5.pocketinfra.com  A  172.16.200.10
~~~~

Query a hostname that will be used by the application:

~~~~console
root@terminal:~# nslookup test-app.lab-ocp5.pocketinfra.com
Server:         10.10.10.1
Address:        10.10.10.1#53

Name:   test-app.lab-ocp5.pocketinfra.com
Address: 172.16.200.10
~~~~

**Why this matters:** DNS maps the application hostname to the Gateway address. The Gateway listener and HTTPRoute then decide how requests for that hostname are handled.

**Verify:** The `Address` returned by `nslookup` should match the Gateway address shown later by `oc get gateway -A`.

## 2. Verify the MetalLB address pool and advertisement

The lab output shows an IPAddressPool named `ipaddresspool-gateway` in `metallb-system`:

~~~~console
root@terminal:~# oc get ipaddresspools.metallb.io/ipaddresspool-gateway -n metallb-system
NAME                    AUTO ASSIGN   AVOID BUGGY IPS   ADDRESSES
ipaddresspool-gateway   true          false             ["172.16.200.10/32"]
~~~~

The recorded L2Advertisement output lists the pools it selects:

~~~~console
root@terminal:~# oc get l2advertisements.metallb.io -n metallb-system
NAME               IPADDRESSPOOLS                                IPADDRESSPOOL SELECTORS   INTERFACES
l2-advertisement   ["ip-address-pool","ipaddresspool-gateway"]
~~~~

The IPAddressPool supplies the address range for MetalLB. The L2Advertisement controls which selected pool addresses MetalLB announces on the network. The recorded output shows `ipaddresspool-gateway` in the advertisement's pool list.

**Verify:** Make sure the pool name used by the Gateway annotation exactly matches the IPAddressPool name. MetalLB's [configuration guide](https://metallb.io/configuration/) describes how pools and L2 advertisements work together.

## 3. Create and verify the GatewayClass

Create `gateway-class.yaml`:

~~~~yaml
apiVersion: gateway.networking.k8s.io/v1
kind: GatewayClass
metadata:
  name: external-gateway-class
spec:
  controllerName: openshift.io/gateway-controller/v1
~~~~

Apply the manifest:

~~~~console
$ oc apply -f gateway-class.yaml
$ oc describe gatewayclass external-gateway-class
~~~~

The GatewayClass identifies which controller manages Gateways that reference it. OpenShift requires the controller name shown in the manifest for its Ingress Operator to manage these Gateway API resources.

The recorded output showed the class as accepted:

~~~~text
Name:         external-gateway-class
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

Check the live status before creating the Gateway:

~~~~console
$ oc get gatewayclass external-gateway-class -o yaml
~~~~

**Expected outcome:** The GatewayClass reports an `Accepted=True` condition. OpenShift documentation describes the required controller value and GatewayClass verification in its [Gateway API guide](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/html/ingress_and_load_balancing/configuring-gateway-api).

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
  infrastructure:
    annotations:
      metallb.io/address-pool: ipaddresspool-gateway
  listeners:
    - name: http
      hostname: "*.lab-ocp5.pocketinfra.com"
      port: 80
      protocol: HTTP
      allowedRoutes:
        namespaces:
          from: Selector
          selector:
            matchLabels:
              gateway-access: "true"
~~~~

The Gateway references the GatewayClass, requests the MetalLB address pool through the infrastructure annotation, and defines an HTTP listener. The namespace selector restricts route attachment to namespaces labelled `gateway-access=true`.

Apply the manifest and check the assigned address and programming status:

~~~~console
$ oc apply -f gateway.yaml
$ oc get gateway -A
$ oc describe gateway project-marvel -n openshift-ingress
~~~~

The recorded output showed the Gateway programmed with address `172.16.200.10`:

~~~~text
NAMESPACE           NAME             CLASS                    ADDRESS         PROGRAMMED   AGE
openshift-ingress   project-marvel   external-gateway-class   172.16.200.10   True         3m59s
~~~~

Inspect the live Gateway manifest:

~~~~console
$ oc get gateway project-marvel -o yaml -n openshift-ingress
~~~~

> **Technical verification required:** The manifest and the captured `last-applied-configuration` use `ipaddresspool-gateway`, but the captured live `spec.infrastructure.annotations` shows `ipaddresspool-gataway` (misspelled). The recorded Gateway had an address and was programmed, but confirm the live annotation value before copying the manifest or treating the output as definitive.

## 5. Create the application and label its namespace

Create the application namespace, add the label required by the Gateway listener, and deploy the test application:

~~~~console
$ oc new-project project-marvel
$ oc label namespace project-marvel gateway-access=true
$ oc new-app --name test-httpd httpd
$ oc get svc
~~~~

- `oc new-project` creates and selects the application namespace.
- `oc label` allows the namespace to match the Gateway's route selector.
- `oc new-app` creates the test application resources.
- `oc get svc` shows the Service name and its exposed ports.

The recorded Service output was:

~~~~text
NAME         TYPE        CLUSTER-IP     EXTERNAL-IP   PORT(S)             AGE
test-httpd   ClusterIP   172.30.83.57   <none>        8080/TCP,8443/TCP   23s
~~~~

The application Service is a ClusterIP Service. The Gateway is the external entry point; the HTTPRoute forwards requests to this in-cluster Service.

## 6. Create the HTTPRoute

Create `httproute.yaml` in the `project-marvel` namespace:

~~~~yaml
apiVersion: gateway.networking.k8s.io/v1
kind: HTTPRoute
metadata:
  name: myapp-route
  namespace: project-marvel
spec:
  parentRefs:
    - name: project-marvel
      namespace: openshift-ingress
  hostnames:
    - test-app.lab-ocp5.pocketinfra.com
  rules:
    - matches:
        - path:
            type: PathPrefix
            value: /
      backendRefs:
        - name: test-httpd
          port: 8080
~~~~

The parent reference attaches the route to the Gateway in `openshift-ingress`. The listener's namespace selector permits this cross-namespace attachment because `project-marvel` has the required label. The hostname and path match incoming requests, and the backend reference points to the Service and port shown in the captured Service output.

Apply the route and check its status:

~~~~console
$ oc apply -f httproute.yaml
$ oc get httproute myapp-route -n project-marvel
$ oc describe httproute myapp-route -n project-marvel
~~~~

The recorded list output showed the route and hostname:

~~~~text
NAME          HOSTNAMES                               AGE
myapp-route   ["test-app.lab-ocp5.pocketinfra.com"]   5s
~~~~

**Verification:** Confirm the route is attached and accepted, and that references are resolved. Also verify the backend Service name and port still match the live Service.

## 7. Test external connectivity

Send a request to the custom hostname:

~~~~console
root@terminal:~# curl http://test-app.lab-ocp5.pocketinfra.com
Its working ...!!!!!
~~~~

**Expected outcome:** The hostname resolves to `172.16.200.10`, the Gateway listener receives the HTTP request on port 80, and the route forwards it to the `test-httpd` Service on port 8080.

## Troubleshooting

| Symptom | Checks |
|---|---|
| DNS returns the wrong address or no address | Confirm the wildcard A record and query the exact application hostname with `nslookup`. |
| Gateway has no address | Check that the selected IPAddressPool exists, contains an available address, and matches the annotation. Inspect the live Gateway spec for the `ipaddresspool-gateway` / `ipaddresspool-gataway` spelling discrepancy. |
| MetalLB assigns an address but clients cannot reach it | Confirm that the L2Advertisement selects the intended pool and that the address is advertised on the expected network. |
| Gateway is not programmed | Inspect the Gateway status and GatewayClass status; confirm the Gateway references the intended class and its listener configuration is accepted. |
| HTTPRoute is not accepted or attached | Confirm the Gateway name and namespace in `parentRefs`, the route namespace label, and that the listener hostname covers the HTTPRoute hostname. |
| Route is accepted but the application does not respond | Confirm the Service exists in `project-marvel`, has endpoints, and exposes port 8080. Check the application separately from DNS and Gateway reachability. |
| Request reaches the wrong application | Check the HTTPRoute hostname and path matches and the backend Service name. |

Useful commands for checking application resources:

~~~~console
$ oc get svc test-httpd -n project-marvel
$ oc get endpoints test-httpd -n project-marvel
$ oc get httproute myapp-route -n project-marvel -o yaml
$ oc get gateway project-marvel -n openshift-ingress -o yaml
~~~~

## Best practices

- Use a dedicated hostname or wildcard domain that is managed in DNS and points to the Gateway address.
- Keep the Gateway listener hostname and HTTPRoute hostname within the same hostname domain.
- Restrict route attachment with a namespace label selector; do not allow every namespace unless that is an intentional design choice.
- Verify that the MetalLB pool contains an unused address and that the L2Advertisement advertises that pool.
- Match the Gateway annotation value exactly to the IPAddressPool name.
- Confirm the backend Service name, port, and endpoints before testing the route.
- Check GatewayClass, Gateway, and HTTPRoute status before debugging the next layer.
- Keep the cluster's default application domain available for workloads that still use the default ingress path.

## Conclusion

This lab demonstrates how to publish an OpenShift application on a custom hostname through a dedicated Gateway API Gateway. MetalLB supplies and advertises the Gateway address, DNS maps the application hostname to that address, and the Gateway plus HTTPRoute direct traffic to the backend Service. The hands-on run recorded a programmed Gateway and a successful HTTP request. Before reusing the example, verify the live MetalLB annotation spelling and confirm that the DNS record, pool, route selector, and Service port match your cluster.

## Suggested tags

OpenShift, Kubernetes, Gateway API, MetalLB, OpenShift Networking, HTTPRoute, DNS

## SEO description

Expose OpenShift applications through a dedicated Gateway API Gateway and custom domain. Configure MetalLB, wildcard DNS, a namespace-restricted Gateway, and an HTTPRoute, then verify the end-to-end traffic path.
