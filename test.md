# PV-PVC-SubPath

**PV Yaml**
```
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


**PVC yaml**
```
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

**PVC yaml. not tested**
```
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


**Deployment file**
```
      - mountPath: /var/www/html
        name: site-data
        subPath: html
    volumes:
    - name: site-data
      persistentVolumeClaim:
        claimName: pvc-01
```

