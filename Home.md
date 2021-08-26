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
