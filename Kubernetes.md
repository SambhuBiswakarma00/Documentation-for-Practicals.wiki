**Setting up kubernetes**
1. Install any container runtime. I have docker installed.
2. Install minikube for practice with single node cluster. You can use kubeadm for multinode cluster. Follow the official minikube installation guide.


# Assignment 1 

1. Tried creating k cluster for 3 nodes using minikube mulitnode addon but not able to do it(mabye i was using ubuntu 2022 and it seems to have some problem). Also tried with ec2 with t2.micro instance but got error because of the insufficent cpus. Instance had 1 cpu but minikube required 2 cpus under free tier. Will try with kubeadm later.
2. You can use the following command for task2.

`kubectl create deployment my-nginx --replicas=3 --image=nginx`
![Screenshot from 2023-09-14 18-16-44](https://github.com/SambhuBiswakarma00/Documentation-for-Practicals/assets/142966523/6654820a-c509-48ed-9ae3-b8ce04586c28)
