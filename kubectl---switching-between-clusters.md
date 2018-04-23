Now I have kubectl configured for k8s deployed in a local network. I would like to switch kubectl between different k8s clusters [easy](https://stackoverflow.com/a/43661208/1024794) without [copying](https://github.com/ypapax/kubernetes/blob/master/copy_config.sh#L10) kubectl `~/.kube/config` file back and force.

Let's get google cloud k8s context https://youtu.be/4WP_uh1Ro4E?t=192
```
gcloud components install kubectl
```
now kubectl works with google cloud k8s cluster
```
$ kubectl get nodes
NAME                                           STATUS    ROLES     AGE       VERSION
gke-cluster-maxim-default-pool-113bb47a-8g5g   Ready     <none>    1h        v1.8.8-gke.0
gke-cluster-maxim-default-pool-113bb47a-lzm0   Ready     <none>    1h        v1.8.8-gke.0
gke-cluster-maxim-default-pool-113bb47a-sc5n   Ready     <none>    1h        v1.8.8-gke.0
```

And I have 2 contexts now: the previous local network k8s and google cloud k8s:
```
$ kubectl config get-contexts
CURRENT   NAME                                                     CLUSTER                                                  AUTHINFO                                                 NAMESPACE
*         gke_hazel-champion-200108_europe-west1-b_cluster-maxim   gke_hazel-champion-200108_europe-west1-b_cluster-maxim   gke_hazel-champion-200108_europe-west1-b_cluster-maxim   
          kubernetes-admin@kubernetes                              kubernetes                                               kubernetes-admin       
```
and can switch between them by command:
```
$ kubectl config use-context kubernetes-admin@kubernetes
Switched to context "kubernetes-admin@kubernetes".
```
```
$ kubectl config get-contexts
CURRENT   NAME                                                     CLUSTER                                                  AUTHINFO                                                 NAMESPACE
          gke_hazel-champion-200108_europe-west1-b_cluster-maxim   gke_hazel-champion-200108_europe-west1-b_cluster-maxim   gke_hazel-champion-200108_europe-west1-b_cluster-maxim   
*         kubernetes-admin@kubernetes                              kubernetes                                               kubernetes-admin    
```                                     
```
$ kubectl get nodes
NAME      STATUS    ROLES     AGE       VERSION
b         Ready     <none>    1d        v1.10.0
gray      Ready     <none>    1d        v1.10.0
night     Ready     <none>    1d        v1.10.0
np3       Ready     master    1d        v1.10.0

```