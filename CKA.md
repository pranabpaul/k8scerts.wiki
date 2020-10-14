# Prepare for CKA – Step by Step


Recently I passed CKA certification test in it's new format started from Sept 2020. It's no longer a 3 hours exam - it's 2 hours in length and consists of 17 questions of various length and weightage. I recommend following steps to prepare for the exam:

**Curriculum:** Go through the latest CKA curriculum or contents/sections of the test. You will find the latest here: https://github.com/cncf/curriculum. It’s important to know it beforehand. Because Kubernetes is a vast subject and not everything is part of the test.

**Basics:** Ensure you are aware of overall Kubernetes as a concept and familiar with the cluster administration basics like nodes, high availability, overlay network/cni, service, load balancers, ingress, volumes etc. In case you are new or not so confident then I’d recommend you learn from one of these online course providers:

* https://www.udemy.com/

* https://cloudacademy.com/

* https://linuxacademy.com/

Or, from Linux Foundation: https://training.linuxfoundation.org/certification/certified-kubernetes-administrator-cka/

**Check your skill:** Here I recommend to take the tests/hands-on-labs in case you have joined one the above mentioned courses. Also prepare your own Kubernetes cluster using Kubeadm and work on it. I preparaed a step by tutorial to build a Kubernetes cluster on Azure using Kubeadm: 

[https://github.com/praProvisioning a Multi Node Kubernetes Cluster on Azure Using kubeadm](https://github.com/pranabpaul/k8scerts/wiki/Provisioning-a-Multi-Node-Kubernetes-Cluster-on-Azure-Using-kubeadm).

**Practice:** This is the most crucial part of your preparation. Prepare your own question banks with some questions on cluster upgrade, cluster level, service and pod level troubleshooting and by combining following 2 sources (although those are targeted for CKAD but you will find some stuffs common) and practice hard so that you can complete 17 questions within 2 hours:

https://github.com/dgkanatsios/CKAD-exercises

https://github.com/bmuschko/ckad-prep

**Links:** It’s obvious for most of us to forget certain commands or steps. During CKA test it’s allowed to keep one tab of chrome open where you can browse pages from kubernetes.io for reference. You can copy and paste command or section of YAML if required. I recommend you keep following links part of your bookmark so that you can get help on time. I enlisted them section wise:

a. cka-Cluster Architecture, Installation and Configuration: 

* https://v1-18.docs.kubernetes.io/docs/tasks/administer-cluster/kubeadm/kubeadm-upgrade/

* https://kubernetes.io/docs/setup/production-environment/tools/kubeadm/high-availability/

* https://kubernetes.io/docs/setup/production-environment/tools/kubeadm/create-cluster-kubeadm/

* https://kubernetes.io/docs/tasks/administer-cluster/configure-upgrade-etcd/

* https://kubernetes.io/docs/tasks/administer-cluster/configure-upgrade-etcd/#built-in-snapshot

* https://kubernetes.io/docs/reference/access-authn-authz/rbac/

* https://kubernetes.io/docs/reference/setup-tools/kubeadm/kubeadm-token/

b. cka-Services and Networking: 

* https://kubernetes.io/docs/concepts/cluster-administration/networking/

* https://kubernetes.io/docs/concepts/services-networking/ingress/

* https://kubernetes.io/docs/concepts/services-networking/ingress-controllers/

* https://kubernetes.io/docs/tasks/administer-cluster/coredns/

* https://kubernetes.io/docs/tasks/administer-cluster/declare-network-policy/

* https://kubernetes.io/docs/concepts/services-networking/network-policies/

* https://kubernetes.io/docs/concepts/services-networking/connect-applications-service/

c. cka-Workload and Scheduling: 

* https://kubernetes.io/docs/concepts/scheduling-eviction/assign-pod-node/

* https://kubernetes.io/docs/concepts/workloads/controllers/deployment/

* https://kubernetes.io/docs/tasks/configure-pod-container/configure-pod-configmap/

* https://kubernetes.io/docs/concepts/configuration/secret/

* https://kubernetes.io/docs/concepts/cluster-administration/manage-deployment/#scaling-your-application

* https://kubernetes.io/docs/concepts/workloads/controllers/statefulset/

* https://kubernetes.io/docs/concepts/workloads/controllers/replicaset/

* https://kubernetes.io/docs/concepts/configuration/manage-resources-containers/

* https://kubernetes.io/docs/tasks/administer-cluster/manage-resources/cpu-default-namespace/

* https://kubernetes.io/docs/tasks/administer-cluster/manage-resources/memory-default-namespace/

d. cka-Storage: 

* https://kubernetes.io/docs/tasks/configure-pod-container/configure-volume-storage/

* https://kubernetes.io/docs/concepts/storage/persistent-volumes/

* https://kubernetes.io/docs/tasks/configure-pod-container/configure-persistent-volume-storage/

* https://kubernetes.io/docs/concepts/storage/storage-classes/

e. cka-Troubleshooting: 

* https://kubernetes.io/docs/concepts/cluster-administratiohttps://kubernetes.io/docs/tasks/debug-application-cluster/debug-application-introspection/n/logging/

* https://kubernetes.io/docs/tasks/debug-application-cluster/determine-reason-pod-failure/

* https://kubernetes.io/docs/tasks/debug-application-cluster/debug-application-introspection/

* https://kubernetes.io/docs/tasks/debug-application-cluster/debug-application/

* https://kubernetes.io/docs/tasks/debug-application-cluster/debug-service/

* https://kubernetes.io/docs/tasks/debug-application-cluster/debug-running-pod/

* https://kubernetes.io/docs/tasks/debug-application-cluster/debug-cluster/

* https://kubernetes.io/docs/tasks/administer-cluster/dns-debugging-resolution/

* https://kubernetes.io/docs/tasks/access-application-cluster/port-forward-access-application-cluster/