Refer https://cheppers.com/deploying-distributed-face-recognition-application-kubernetes for the motivation/design of this application. Yet DON'T follow the instructions in that doc to set up the application. They are incomplete and there are errors.

Do as follows.

## Start a Arktos cluster

Clone a repo of https://github.com/CentaurusInfra/arktos, and start a test Arktos cluster using the following command:
```
ENABLE_HOSTPATH_PROVISIONER=true hack/arktos-up.sh
```

Note that "ENABLE_HOSTPATH_PROVISIONER=true" is a must. The PV/PVC won't work if it is missing.

## Repo Clone

Clone the repo of https://github.com/chenqianfzh/kube-cluster-sample.git, which is a repo I forked from https://github.com/Skarlso/kube-cluster-sample.git with some fixes. 

Then Go to the root folder of this repo.

## Application Setup

### context configuration
Run
```
kubectl create ns face

kubectl config set-context kube-face-cluster --namespace=face

kubectl config use-context kube-face-cluster
```

### label the nodes
Run
```
kubectl label nodes  $(kubectl get nodes --no-headers | awk '{print $1}') local-pvc=true
```

### set up the mysql DB

Deploy the MySql deployment.

```
kubectl apply -f ./kube_files/secret.yaml

kubectl create configmap db-bootstrap --from-file=database_setup.sql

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

That commnad should start a client console to mysql. You can run commands as follows to check the data structures to verify that DB is set up correctly
```
mysql> show databases;
+--------------------+
| Database           |
+--------------------+
| information_schema |
| kube               |
| mysql              |
| performance_schema |
| sys                |
+--------------------+
5 rows in set (0.00 sec)

mysql> use kube;
Reading table information for completion of table and column names
You can turn off this feature to get a quicker startup with -A

Database changed
mysql> show tables;
+----------------+
| Tables_in_kube |
+----------------+
| images         |
| person         |
| person_images  |
+----------------+
3 rows in set (0.01 sec)

mysql> exit
Bye
```

### set up the other components
First, set up the storage:
```
mkdir -p /tmp/known_people

mkdir -p /tmp/unknown_people

yes | cp -rf ./face_recognition/known_people/* /tmp/known_people/

yes | cp -rf ./face_recognition/unknown.jpg /tmp/unknown_people/

kubectl apply -f ./kube_files/face_recognition_pv_unknown.yaml

kubectl apply -f ./kube_files/face_recognition_pv_known.yaml

kubectl apply -f ./kube_files/face_recognition_pvc_unknown.yaml

kubectl apply -f ./kube_files/face_recognition_pvc_known.yaml
```
Run the following commands and make sure they return successfully:
```
kubectl apply -f ./kube_files/nsqlookup.yaml

kubectl apply -f  receiver/kube_files/receiver.yaml

kubectl apply -f   image_processor/kube_files/image_processor.yaml

kubectl apply -f ./kube_files/face_recognition.yaml

kubectl apply -f ./kube_files/frontend.yaml
```

Run the following commands and keep them running:
```
kubectl port-forward $(kubectl get pods -n face | grep receiver |  awk '{print $1}') 8000:8000

kubectl port-forward $(kubectl get pods -n face | grep frontend |  awk '{print $1}') 8081:8081
```

### Verify all the components are up and running:
Run command 
```
kubectl get pods -n face
```

You should see all the pods are in "Running" state.

## End-to-End Verification
Run command
```
curl -d '{"path":"/home/ubuntu/go/src/k8s.io/kube-cluster-sample/face_recognition/unknown.jpg"}' http://127.0.0.1:8000/image/post
```

You should get a successful return like: 
```
got path: {Path:/home/ubuntu/go/src/k8s.io/kube-cluster-sample/face_recognition/unknown.jpg}
got paths: {Paths:[{Path:/home/ubuntu/go/src/k8s.io/kube-cluster-sample/face_recognition/unknown.jpg}]}
image saved with id: 1
image sent to nsq
```

Start a client console to mysql using command
```
mysql -ptcp -h127.0.0.1 -P3306 -uroot -ppassword123
```

You should get a similar output when you run the sql command as below, which shows this request is processed:
```
mysql> select * from kube.images;
+----+------------------------------------------------------------------------------+--------+--------+
| id | path                                                                         | person | status |
+----+------------------------------------------------------------------------------+--------+--------+
|  1 | /home/ubuntu/go/src/k8s.io/kube-cluster-sample/face_recognition/unknown.jpg  |     -1 |      0 |
+----+------------------------------------------------------------------------------+--------+--------+
1 rows in set (0.00 sec)
```






