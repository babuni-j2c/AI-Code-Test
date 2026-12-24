# Mounting a Subdirectory from a Persistent Volume in OpenShift

This example shows a PersistentVolume (PV), a PersistentVolumeClaim (PVC), and a Deployment fragment that mounts the `html` subdirectory of the volume. The manifests are based on the original working notes. The alternative PVC example was marked as untested.

## Prerequisites

- An OpenShift project named `netpol-ns`.
- An NFS export at `/exports-ocp` and an NFS server address reachable from the cluster. Verify the address in the PV example before using it.
- Permission to create the PV and PVC and update the Deployment in the target environment.

## Define the PersistentVolume

The PV specifies 10 GiB of NFS storage and references the claim `pvc-01` in `netpol-ns`.

```yaml
apiVersion: v1
kind: PersistentVolume
metadata:
  name: pv-01
spec:
  storageClassName: nfs-storage
  capacity:
    storage: 10Gi
  accessModes:
    - ReadWriteOnce
  nfs:
    server: 192.168.50.25o
    path: /exports-ocp
  claimRef:
    name: pvc-01
    namespace: netpol-ns
```

**Needs verification** The server value ends in the letter `o` in the original example. Confirm the intended address before applying the manifest.

## Define the PersistentVolumeClaim

The claim requests 10 GiB in the `netpol-ns` namespace.

```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: pvc-01
  namespace: netpol-ns
spec:
  accessModes:
  - ReadWriteOnce
  resources:
    requests:
      storage: 10Gi
```

**Needs verification** The PV specifies `nfs-storage`, while this PVC omits `storageClassName`. Check the cluster's default StorageClass and confirm that the claim can bind to the intended PV.

## Untested PVC variant

The following variant appeared in the original notes and was not tested. Its `supPath` field needs correction or removal after verification. Kubernetes specifies `subPath` on a container's volume mount, as shown in the Deployment fragment below.

```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: pvc-01
  namespace: netpol-ns
spec:
  accessModes:
  - ReadWriteOnce
  supPath: demo
  resources:
    requests:
      storage: 10Gi
```

## Mount the subdirectory in the Deployment

This fragment references `pvc-01` as `site-data` and mounts its `html` subdirectory at `/var/www/html` inside the container. It is a fragment of a Deployment's pod template and cannot be applied on its own.

```yaml
      - mountPath: /var/www/html
        name: site-data
        subPath: html
    volumes:
    - name: site-data
      persistentVolumeClaim:
        claimName: pvc-01
```

Place the mount entry under the container's `volumeMounts` and the volume entry under the pod template's `volumes`. The two entries use the same volume name.

## Expected outcome and troubleshooting

After the PV and PVC are created and the Deployment uses the claim, the expected outcome is a bound claim and a container that sees the volume's `html` subdirectory at `/var/www/html`. These outcomes were not independently tested here.

- If the claim remains pending, check the storage class, requested capacity, access modes, and the PV's claim reference.
- If the container cannot mount the volume, check the pod events, NFS server address, export path, and access to the intended subdirectory.
- If the wrong files appear, compare the `subPath` value with the directory on the mounted volume.

## Conclusion

The PVC connects the workload to persistent storage, and the container's `subPath` selects the directory to mount. Verify the NFS address and claim binding before testing the Deployment.

## References

- [Kubernetes persistent volumes](https://kubernetes.io/docs/concepts/storage/persistent-volumes/)
- [Kubernetes volumes and subdirectories](https://kubernetes.io/docs/concepts/storage/volumes/)

## Suggested tags

OpenShift, Kubernetes, PersistentVolume, PersistentVolumeClaim, NFS, subPath

## SEO description

An OpenShift example of mounting an NFS-backed persistent volume subdirectory with a PVC and a Deployment, including checks for common issues.
