# Deploy-Backend-with-Kubernetes
In this project, I will deploy the backend of an application with Kubernetes.

# Deploy Backend with Kubernetes


**Author:** Darryl Brown  
**Email:** darrylbrown1991@gmail.com

---

## Deploy Backend with Kubernetes

![Image](http://learn.nextwork.org/sincere_vermilion_playful_beaver/uploads/aws-compute-eks4_6cfb382f2)

---

## Introducing Today's Project!

In this project, I will deploy the backend of an application with Kubernetes.

### Tools and concepts

I used Kubernetes, AWS ECR, kubectl, Docker, Git, eksctl, Kubernetes, EC2, IAM, Amazon EKS to deploy the backend of an application. Key concepts include applying manifest files, building container images and pushing the to a container registry. 

### Project reflection

This project took me approximately 40 minutes. The most challenging part was verifying deployment in EKS console. My favorite part was seeing the creation and deploying backend and using Kubernetes. 

---

## Project Set Up

### Kubernetes cluster

To set up today's project, I launched a Kubernetes cluster. The cluster's role in this deployment is to be the control center for using Kubernetes and orchestrating all the containers that will be running the application I want to deploy.

### Backend code

I retrieved my backend code by pulling my developer team members repository from Github, so I have a local copy of their work. Pulling code is essential to this deployment because I need access it to build a container image of my application so Kubernetes will deploy.

### Container image

Once I cloned the backend code, I built a container image because Kubernetes needs the application to be packaged and containerized in an image to deploy. Without an image, it would be difficult for Kubernetes to deploy my application consistently across a cluster.

I also pushed the container image to a container registry, which is Amazon ECR Elastic Container Registry. ECR facilitates scaling for my deployment because my Kubernetes cluster can pull whatever is the latest image in my repository on demand, which makes deployments stay consistent across all my nodes automatically.

---

## Manifest files

Kubernetes manifests are a set of instructions that tells Kubernetes how to run the application. Kubernetes uses it to know what the app needs, like which containers to run, how many copies to create, and how much memory to allocate. Manifests are helpful because without manifests, Kubernetes wouldn’t know how to set up and manage the application automatically. I'd have to manually configure each container every time I deploy, which would be confusing, error prone, and hard to repeat. Manifests make deployment much more simple and consistent.

A Deployment manifest manages the setting up the deployment resource that's responsible for creating containers, rolling out update across my EKS cluster The container image URL in my Deployment manifest tells Kubernetes where my image is.

A Kubernetes Service exposes the application making it accessible to network traffic instead of application just being accessible from inside the cluster. You need a Service manifest because the deployment manifest takes care of creating and managing the application expect how user or other apps will get access. No service manifest equals no traffic. My Service manifest sets up a node port and target port, which means it maps traffic that gets port 8080 of the Service to port 8080 of the container running the application.

![Image](http://learn.nextwork.org/sincere_vermilion_playful_beaver/uploads/aws-compute-eks4_b01876554)

---

## Backend Deployment!

To deploy my backend application, I applied the manifest files that i created. Applying the manifest files means giving Kubernetes the templates for creating the deployment and services resources to deploy plus expose the application. 

### kubectl

Kubectl is the command-line tool for interacting with Kubernetes resources, once the cluster is up and running. I'm using it to apply the manifests and deploy the application. I can't use eksctl for the job because it's great for setting up and deleting the EKS cluster and configuring its settings. But, when it comes to deploying applications and managing resources within the cluster, kubectl is the tool to use.

![Image](http://learn.nextwork.org/sincere_vermilion_playful_beaver/uploads/aws-compute-eks4_6cfb382f2)

---

## Verifying Deployment

My extension for this project is to use the EKS console to verify my deployment. I had to set up IAM access policies because I don't have access to see my clusters nodes by default. I set up access by running a create identity mapping in the EC2 terminal.  

Once I gained access into my cluster's nodes, I discovered pods running inside each node. In Kubernetes, pods bundle containers together so they can work as a unit. Pods are the smallest things you can deploy. You can't deploy containers on their own, they must be inside a pod. In more technical terms, you can call pods the smallest deploy able units in Kubernetes.
Containers in a pod share the same network space and storage so they can communicate and share data more efficiently.

The EKS console shows me the events for each pod, where I could see the container image getting pulled and use to create a new container running the backend application. This validated that the deployment was successful, the backend is deployed/running. 

![Image](http://learn.nextwork.org/sincere_vermilion_playful_beaver/uploads/aws-compute-eks4_3b391f873)

---

---
