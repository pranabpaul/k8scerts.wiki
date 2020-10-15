# Provisioning a Multi-Node Kubernetes Cluster on Azure Using kubeadm

CKA certification demands you understand the construct of a Kubernetes cluster. How to deploy and upgrade a multi-node high available cluster, how to troubleshoot a non-functioning node etc. There are various ways of implementing Kubernetes cluster. But for CKA certification you should use Kubeadm as the questions are based on it. Here are few ways other than Kubeadm:

Minikube: https://kubernetes.io/docs/tasks/tools/install-minikube/ (To install a single node Kubernetes Cluster. This is for dev/test purpose. Doesn't have any significance when it comes to CKA as such).

Kubernetes the hard way: https://github.com/ivanfioravanti/kubernetes-the-hard-way-on-azure (This is a lengthy process and real hard way of implementing multi-node Kubernetes cluster. Good for deep learning. Not essential for the certification purpose).

Here is a step by step process to implement a multi-node Kubernetes cluster on Azure using Kubeadm and upgrade:

Set up Azure Resources: https://github.com/pranabpaul/k8scerts/blob/main/azure-resources

Install Docker and Kubernetes to all nodes: https://github.com/pranabpaul/k8scerts/blob/main/install

Start deploying the master and worker nodes: https://github.com/pranabpaul/k8scerts/blob/main/configure

Perform tests: https://github.com/pranabpaul/k8scerts/blob/main/test

Upgrade the cluster: https://github.com/pranabpaul/k8scerts/blob/main/upgrade