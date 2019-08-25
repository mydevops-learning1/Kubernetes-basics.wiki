# Q&A

What is CNCF?
Cloud Native Computing Foundation


What is Containerization?
Both Bundling application and its dependencies AND An OS level Virtualization Technique

Kubernetes was developed by _____ and is maintained by ______
Google,CNCF(Cloud Native computing foundation)

What is the Short form and a popular name of Kubenetes?
K8s

The Minikube cluster has_____master and _____nodes.
one, one - 

What is Minikube?
Light weight Version of Kubernetes

Which command is used to check the minikube version?
minikube version

Which of the following are conatiner orchestration systems?
Docker Swarm and Kubernetes

What is Kubernetes?
Container Orchestration Platform

What is the Container Orchestration platform provided by Dockers?
Docker Swarm



etcd - key value store



Kubelet is required on every Node?
false

Kubernetes Architectutre consists of ______
Master and Node

Kube-scheduler is used to assign nodes to_____
newly created pods that aren’t assigned any nodes


The Kubernetes CLI tool is called______
kubectl

Kubernetes cluster must contain only one Master?
false

Nodes contain_____ and pods contain_______.
Pods, Container

Which of the following commands do we use to open up a proxy on localhost for the Kubernetes cluster?
Kubectl-proxy

Which of these is a Node component
Kube-proxy and kubelet

What is container runtime?
Software to execute containers

Master and Node can run on the same machine.
false

The Names inside a namespace can be similar
false

Logical group of similar type of containers is called______.
pods

Which of these is not a Service Spec?
podIP

What are labels?
Key-value pair to organize and select attributes of an object

_____is a system generated string that uniquely identifies an object.
UID

What are Objects used for?
Define the state of the cluster

Pods have a well defined lifecycle
TRUE

How are Persistent volumes different from the Volumes used by containers
They have a lifecycle different than that of Pods

Objects are used to maintain the ______ state.
Desired State 

Which command is used to create an object?
$kubectl create