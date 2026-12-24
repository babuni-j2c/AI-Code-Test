
# MINIO standalone server configuration:
# OADP Setup 

https://www.centosblog.com/install-configure-minio-object-storage-server-centos-linux/
```
1)	Install RHEL/CentOS vm
2)	Create additional 500GiB HDD.
3)	Create a LVM FS and mount it /opt/minio/minio-data
4)	Use above mount point for the minio storage
```

# Installation steeps:
```
$useradd -s /sbin/nologin -d /opt/minio minio
```
```
$mkdir -p /opt/minio/bin

$mkdir /opt/minio/minio-data
```
```
$wget https://dl.minio.io/server/minio/release/linux-amd64/minio -O /opt/minio/bin/minio
```
```
$chmod +x /opt/minio/bin/minio
```
```
$vim /opt/minio/minio.conf
MINIO_VOLUMES=/opt/minio/minio-data
```
```
$chown -R minio:minio /opt/minio
```
```
$vim /etc/systemd/system/minio.service

[Unit]
Description=Minio
Documentation=https://docs.minio.io
Wants=network-online.target
After=network-online.target
AssertFileIsExecutable=/opt/minio/bin/minio

[Service]
WorkingDirectory=/opt/minio

User=minio
Group=minio

PermissionsStartOnly=true

EnvironmentFile=-/opt/minio/minio.conf
ExecStartPre=/bin/bash -c "[ -n \"${MINIO_VOLUMES}\" ] || echo \"Variable MINIO_VOLUMES not set in /opt/minio/minio.conf\""

ExecStart=/opt/minio/bin/minio server $MINIO_OPTS $MINIO_VOLUMES

StandardOutput=journal
StandardError=inherit

#Specifies the maximum file descriptor number that can be opened by this process

LimitNOFILE=65536

#Disable timeout logic and wait until process is stopped
TimeoutStopSec=0

#SIGTERM signal is used to stop Minio

KillSignal=SIGTERM

SendSIGKILL=no

SuccessExitStatus=0

[Install]
WantedBy=multi-user.target
```
```
$systemctl enable minio &amp;&amp; systemctl start minio

$systemctl status minio

$grep -E 'accessKey|secretKey' /opt/minio/.minio/config.json
```

# If above command does not work.

**Defaults username/password is minioadmin/minioadmin**

Note: Once you are logging to web-ui, create your own username and password with admin permission and create a service account for creating openshift secret for AODP connection to minio server.


# MINIO client installation and configuration: Optional

Check the connectivity using minio client.
https://installvirtual.com/install-minio-server-on-centos-7/

#	Download the minio client
```
wget https://dl.minio.io/client/mc/release/linux-amd64/mc
$chmod +x mc
$cp mc /usr/local/bin/mc
$cp mc /usr/local/sbin/mc
```
#	Configure minio instance
```
$mc config host add minio http://localhost:9000 username password
```
#	Create minio bucket and add some files. Validate from web-ui
```
$mc mb minio/photos
$mc ls minio/photos
$mc cp file01 minio/photos
$mc ls minio/photos
```

# Configuring OADP operator on OpenShift Cluster:


**1)	Install OADP operator from openshift operator Hub.**

**2)	Create secret using minio accesskey and secretkey.**
```
$cat ./credentials-velero 
[default]
aws_access_key_id=QG8UELWA42O3LUDC514W
aws_secret_access_key=36m0xCA++2etRL2TNbVY3okE6rDLv5cHWHFJqER1
```

**3)	Create OpenShift secret.**
```
$ oc create secret generic cloud-credentials -n openshift-adp --from-file cloud=credentials-velero
```
**4)	Configure Data Protection Application using below yaml file.**
```
[root@services OADP]# cat dpa.yaml 
kind: DataProtectionApplication
apiVersion: oadp.openshift.io/v1alpha1
metadata:
  name: velero-sample
  namespace: openshift-adp
spec:
  backupLocations:
    - velero:
        config:
          profile: default
          region: us-west-rack-2
          insecureSkipTLSVerify: "true"
          s3Url: "http://10.1.13.100:9000"
          s3ForcePathStyle: 'true'
        credential:
          key: cloud
          name: cloud-credentials
        default: true
        objectStorage:
          bucket: oadp
          prefix: data
        provider: aws
  configuration:
    restic:
      enable: true
    velero:
      defaultPlugins:
        - openshift
        - aws
[root@services OADP]#
```

**5)	After created DPA, check the web-ui side, BackupStorageLocation and DPA instances should be on ready state. And Velero, restic, AWS registry pods are on running state.**
```
$oc get backupstoragelocation
$oc get resticrepository
```

**6)	Check the same status from Velero pod.**
```
$./Velero --help
$./Velero get backup-location
$./Velero restic --help
$./Velero restic repo get 
```

**7)	Create project backup from web-ui or cli.**
```
$cat backup-restic.yaml 
apiVersion: velero.io/v1
kind: Backup
metadata:
  name: backup-01
  labels:
    velero.io/storage-location: default
  namespace: openshift-adp
spec:
  defaultVolumesToRestic: true
  includedNamespaces:
  - demo
  includeClusterResources: true
  storageLocation: velero-sample-1
  ttl: 720h0m0s
$
```
**8)	Restore the project using above backup.**
```
$cat restore.yaml 
apiVersion: velero.io/v1
kind: Restore
metadata:
  namespace: oadp-operator
  name: restore-01
spec:
  backupName: backup-01
  restorePVs: true
  includedNamespaces:
    - demo
  namespaceMapping:
    demo: demo-restore
$
 ``` 
**9)	Validate all the Kubernetes resources with pv/pvc data got restored successfully or not.**







