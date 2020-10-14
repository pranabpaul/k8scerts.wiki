# Provisioning a Multi-Node Kubernetes Cluster on Azure Using kubeadm

CKA certification demands you understand the construct of a Kubernetes cluster. How to deploy and upgrade a multi-node high available cluster, how to troubleshoot a non-functioning node etc. There are various ways of implementing Kubernetes cluster. But for CKA certification you should use Kubeadm as the questions are based on it. Here are few ways other than Kubeadm:

Minikube: https://kubernetes.io/docs/tasks/tools/install-minikube/ (To install a single node Kubernetes Cluster. This is for dev/test purpose. Doesn't have any significance when it comes to CKA as such).

Kubernetes the hard way: https://github.com/ivanfioravanti/kubernetes-the-hard-way-on-azure (This is a lengthy process and real hard way of implementing multi-node Kubernetes cluster. Good for deep learning. Not essential for the certification purpose).

Here is a step by step process to implement a multi-node Kubernetes cluster on Azure using Kubeadm and upgrade:

Set up Azure Resources: https://gist.github.com/pranabpaul/5cee4fe354079dba9e2bb52430c4b91d

Install Docker and Kubernetes to all nodes: https://gist.github.com/pranabpaul/2ba3c611d1a39e62ba8d321705f0cf8a

Start deploying the master and worker nodes: https://gist.github.com/pranabpaul/4c12db88001c22ae6e8ab8e6e691e39c

Perform tests: https://gist.github.com/pranabpaul/058964b121cea2ae333777d4375cf291

Upgrade the cluster: https://gist.github.com/pranabpaul/5884e48221d2d659a6c0b39ad451e1ac