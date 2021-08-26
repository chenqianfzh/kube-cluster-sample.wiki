# Procedure to Set Up A Distributed Face Recognition Application in Arktos

Refer https://cheppers.com/deploying-distributed-face-recognition-application-kubernetes for the motivation and the design of this application. Yet DON'T follow the instructions in that doc to set up the application. It is incomplete. 

## Start a Arktos cluster

Clone a repo of https://github.com/CentaurusInfra/arktos, and start a test Arktos cluster using the following command:
```
ENABLE_HOSTPATH_PROVISIONER=true hack/arktos-up.sh
```

Note that "ENABLE_HOSTPATH_PROVISIONER=true" is a must. All the PV/PVC setup will fail if it is missing.

## Repo Clone

Clone the repo of https://github.com/chenqianfzh/kube-cluster-sample.git, which is repo I forked with some fixes. 

Then Go to the root folder of the kube-cluster-sample repo.

## Application Setup

### context configuration
```
kubectl create ns face

kubectl config set-context kube-face-cluster --namespace=face

kubectl config use-context kube-face-cluster
```

### label the nodes
```
kubectl label nodes  $(kubectl get nodes --no-headers | awk '{print $1}') local-pvc=true
```

### set up the mysql DB

Deploy the MySql deployment.

```
kubectl apply -f ./kube_files/secret.yaml

kubectl create configmap db-bootstrap --from-file=database_setup.sql

kubectl apply -f ./kube_files/face_recognition_pv_unknown.yaml

kubectl apply -f ./kube_files/face_recognition_pv_known.yaml

kubectl apply -f ./kube_files/face_recognition_pvc_unknown.yaml

kubectl apply -f ./kube_files/face_recognition_pvc_known.yaml

kubectl apply -f ./kube_files/mysql.yaml
```

Run the following command and keep it running
```
kubectl port-forward $(kubectl get pods -n face | grep mysql |  awk '{print $1}') 3306:3306
```

Verify that the MySql DB is up and running with the following command:
```
mysql -ptcp -h127.0.0.1 -P3306 -uroot -ppassword123
```

You should see an output similar to the following:
```
mysql>
mysql>
mysql> show databases;
+--------------------+
| Database           |
+--------------------+
| information_schema |
| kube               |
| mysql              |
| performance_schema |
+--------------------+
4 rows in set (0.00 sec)
mysql> exit
Bye
```


