# kubernetes-demo
RK Kubernetes Practical Demos for Learning 

## Best Practices:

**kubectl run: **

Using the kubectl run command can help in generating a YAML template. And sometimes, you can even get away with just the kubectl run command without having to create a YAML file at all. For example, if you were asked to create a pod or deployment with a specific name and image, you can simply run the kubectl run command.

Use the below set of commands and try the previous practice tests again, but this time, try to use the below commands instead of YAML files. Try to use these as much as you can going forward in all exercises.

Reference (Bookmark this page for the exam. It will be very handy):

https://kubernetes.io/docs/reference/kubectl/conventions/

**Create an NGINX Pod**

kubectl run nginx --image=nginx


Generate POD Manifest YAML file (-o yaml). Don’t create it(–dry-run)

kubectl run nginx --image=nginx --dry-run=client -o yaml


**Create a deployment**

kubectl create deployment --image=nginx nginx


Generate Deployment YAML file (-o yaml). Don’t create it(–dry-run)


kubectl create deployment --image=nginx nginx --dry-run=client -o yaml


Generate Deployment YAML file (-o yaml). Don’t create it(–dry-run) and save it to a file.


kubectl create deployment --image=nginx nginx --dry-run=client -o yaml > nginx-deployment.yaml


Make necessary changes to the file (for example, adding more replicas) and then create the deployment.


kubectl create -f nginx-deployment.yaml

OR

In k8s version 1.19+, we can specify the –replicas option to create a deployment with 4 replicas.


kubectl create deployment --image=nginx nginx --replicas=4 --dry-run=client -o yaml > nginx-deployment.yaml

Key Nodes:


## Case1:   Node Affinity     


To find which nodes can the pods for the blue deployment be placed on?


Check if controlplane and node01 have any taints on them that will prevent the pods to be scheduled on them. If there are no taints, the pods can be scheduled on either node.

So run the following command to check the taints on both nodes.

kubectl describe node controlplane | grep -i taints

kubectl describe node node01 | grep -i taints


## Case02: Edit Deployments:


With Deployments, you can easily edit any field/property of the POD template. Since the pod template is a child of the deployment specification, with every change the deployment will automatically delete and create a new pod with the new changes. So if you are asked to edit a property of a POD part of a deployment you may do that simply by running the command


kubectl edit deployment my-deployment.


## Case:3 Kubernetes Components:


An overview of the key components that make up a Kubernetes cluster.

This page provides a high-level overview of the essential components that make up a Kubernetes cluster.


Components of Kubernetes:

The components of a Kubernetes cluster


## Core Components:

A Kubernetes cluster consists of a control plane and one or more worker nodes. Here's a brief overview of the main components:

Control Plane Components:

Manage the overall state of the cluster:

kube-apiserver:

The core component server that exposes the Kubernetes HTTP API.

etcd:

Consistent and highly-available key value store for all API server data.


kube-scheduler:


Looks for Pods not yet bound to a node, and assigns each Pod to a suitable node.
kube-controller-manager:


Runs controllers to implement Kubernetes API behavior.
cloud-controller-manager (optional)


Integrates with underlying cloud provider(s).


Node Components:


Run on every node, maintaining running pods and providing the Kubernetes runtime environment:

kubelet:

Ensures that Pods are running, including their containers.


kube-proxy (optional)


Maintains network rules on nodes to implement Services.


Container runtime:


Software responsible for running containers. Read Container Runtimes to learn more.


<img width="1277" height="624" alt="Screenshot 2026-12-27 at 10 09 48 PM" src="https://github.com/user-attachments/assets/9d29fa09-73bd-449d-9d59-a2c19e8f6095" />

<img width="1279" height="656" alt="Screenshot 2026-12-27 at 10 10 19 PM" src="https://github.com/user-attachments/assets/b03a1b64-61d2-43bf-ac6a-2d0eb015546f" />

<img width="1030" height="642" alt="Screenshot 2026-12-27 at 10 11 30 PM" src="https://github.com/user-attachments/assets/6a11599e-c8b4-4c69-882c-92ce2f76dd26" />

<img width="1128" height="670" alt="Screenshot 2026-12-27 at 10 11 51 PM" src="https://github.com/user-attachments/assets/08a2b82b-fbab-4622-995c-f9397f9dd843" />

<img width="1252" height="555" alt="Screenshot 2026-12-27 at 10 15 55 PM" src="https://github.com/user-attachments/assets/b225496f-e467-4dbc-b55b-ea2f7474e24f" />

<img width="1122" height="647" alt="Screenshot 2026-12-27 at 10 12 08 PM" src="https://github.com/user-attachments/assets/7d592d2e-d2d4-4399-a591-98a7ce13d33c" />


<img width="523" height="694" alt="Screenshot 2026-12-28 at 12 02 48 PM" src="https://github.com/user-attachments/assets/77f5dbff-23c8-4792-b045-24c2cca4a76e" />

<img width="936" height="692" alt="Screenshot 2026-12-28 at 5 57 29 PM" src="https://github.com/user-attachments/assets/7d96755c-2e16-4624-a5e5-9d0ce01fc338" />
<img width="941" height="702" alt="Screenshot 2026-12-28 at 6 14 02 PM" src="https://github.com/user-attachments/assets/5e1a4235-0fc5-4a18-a0bc-43a0c3ded20f" />
<img width="944" height="686" alt="Screenshot 2026-12-28 at 6 14 20 PM" src="https://github.com/user-attachments/assets/cc3395dd-7809-42bc-9928-1503d1a2cb59" />
<img width="945" height="711" alt="Screenshot 2026-12-28 at 9 12 12 PM" src="https://github.com/user-attachments/assets/87269acb-6648-4056-8246-f1d8fff4e7fe" />


<img width="945" height="722" alt="Screenshot 2026-12-29 at 1 39 49 PM" src="https://github.com/user-attachments/assets/b3d45eeb-4441-4b5f-b728-832022e8a126" />
<img width="909" height="666" alt="Screenshot 2026-12-29 at 3 52 03 PM" src="https://github.com/user-attachments/assets/3533915a-d26b-4ce3-8ac8-126acfa0a686" />
<img width="936" height="652" alt="Screenshot 2026-12-29 at 4 08 02 PM" src="https://github.com/user-attachments/assets/97ad622f-e54c-47a2-bf61-1266ee16052c" />
<img width="944" height="676" alt="Screenshot 2026-12-29 at 4 15 23 PM" src="https://github.com/user-attachments/assets/137ebe71-1930-4c00-81ea-e91a7a879c0e" />
<img width="938" height="700" alt="Screenshot 2026-12-30 at 1 17 56 PM" src="https://github.com/user-attachments/assets/1f9604a2-866e-49eb-a599-3604a7b3a8a6" />

<img width="946" height="599" alt="Screenshot 2026-12-30 at 3 26 49 PM" src="https://github.com/user-attachments/assets/6c4d40a4-0484-460d-8601-361148f6e596" />


<img width="943" height="613" alt="Screenshot 2026-12-30 at 4 45 23 PM" src="https://github.com/user-attachments/assets/c2493123-5b97-4f3d-bdd8-1503f8039bda" />
<img width="958" height="652" alt="Screenshot 2026-12-30 at 5 04 29 PM" src="https://github.com/user-attachments/assets/ec4b4665-a92a-4b16-bc95-c3adf3745eee" />


<img width="943" height="613" alt="Screenshot 2026-12-30 at 4 45 23 PM" src="https://github.com/user-attachments/assets/8feb6dab-8ebe-435d-86fd-ff0c62c657c1" />
<img width="937" height="546" alt="Screenshot 2026-12-30 at 5 08 30 PM" src="https://github.com/user-attachments/assets/3bbc66c7-c69b-4e30-a22e-ca8a8402af76" />
<img width="1421" height="733" alt="Screenshot 2026-12-30 at 5 11 11 PM" src="https://github.com/user-attachments/assets/4327d6bf-ff23-4fd8-835e-ac3105f12ae1" />
<img width="950" height="391" alt="Screenshot 2026-12-30 at 5 11 26 PM" src="https://github.com/user-attachments/assets/433c486c-97be-4c3b-b217-063b2c5db1ab" />


<img width="955" height="386" alt="Screenshot 2026-12-30 at 5 27 39 PM" src="https://github.com/user-attachments/assets/33d08ad1-8d5f-448f-8157-e1baef4fb7b4" />
<img width="1068" height="360" alt="Screenshot 2026-12-30 at 5 31 18 PM" src="https://github.com/user-attachments/assets/42ca36f4-0a05-4bb1-b0e9-b7b3575d0a71" />
<img width="947" height="398" alt="Screenshot 2026-12-30 at 5 31 44 PM" src="https://github.com/user-attachments/assets/58646399-67e4-4527-acaf-49990f844d9d" />
<img width="637" height="406" alt="Screenshot 2026-12-30 at 5 32 59 PM" src="https://github.com/user-attachments/assets/c52b590a-3bec-4828-bf82-4aa78ddadb24" />
<img width="496" height="574" alt="Screenshot 2026-12-30 at 5 33 50 PM" src="https://github.com/user-attachments/assets/60ff720b-2c81-4c4c-b399-cf07b620b8d7" />
<img width="862" height="633" alt="Screenshot 2026-12-30 at 5 34 31 PM" src="https://github.com/user-attachments/assets/99508a54-f396-41b4-9a6b-2bbfe98b9a1f" />
<img width="1128" height="529" alt="Screenshot 2026-12-30 at 5 35 10 PM" src="https://github.com/user-attachments/assets/bc1b97d3-7677-41a7-be3f-5fadb88bfc0e" />
<img width="583" height="637" alt="Screenshot 2026-12-30 at 5 36 04 PM" src="https://github.com/user-attachments/assets/336636b7-c402-4ad2-b438-0f8b0f97d775" />
<img width="1075" height="351" alt="Screenshot 2026-12-30 at 5 36 20 PM" src="https://github.com/user-attachments/assets/485e0ae3-5db8-4ae0-bed1-516c83b8468b" />
<img width="1069" height="314" alt="Screenshot 2026-12-30 at 5 37 05 PM" src="https://github.com/user-attachments/assets/d3342806-e157-4b1e-b4a5-3379df9216cd" />




Case:4  A note on Secrets:


Remember that secrets encode data in base64 format. Anyone with the base64 encoded secret can easily decode it. As such the secrets can be considered not very safe.


The concept of safety of the Secrets is a bit confusing in Kubernetes. The Kubernetes documentation page and a lot of blogs out there refer to secrets as a “safer option” to store sensitive data. They are safer than storing in plain text as they reduce the risk of accidentally exposing passwords and other sensitive data. In my opinion, it’s not the secret itself that is safe, it is the practices around it.


Secrets are not encrypted, so it is not safer in that sense. However, some best practices around using secrets make it safer. As in best practices like:


Not checking in secret object definition files to source code repositories.
Enabling Encryption at Rest for Secrets so they are stored encrypted in ETCD.
Also, the way Kubernetes handles secrets. Such as:


A secret is only sent to a node if a pod on that node requires it.


Kubelet stores the secret into a tmpfs so that the secret is not written to disk storage.


Once the Pod that depends on the secret is deleted, kubelet will delete its local copy of the secret data as well.


Read about the protections and risks of using secrets here.


Having said that, there are other better ways of handling sensitive data like passwords in Kubernetes, such as using tools like Helm Secrets, and HashiCorp Vault.


**Case5:  Self-Healing Applications**


Kubernetes supports self-healing applications through ReplicaSets and Replication Controllers. The replication controller helps ensure that a POD is re-created automatically when the application within the POD crashes. It helps in ensuring enough replicas of the application are running at all times.


Kubernetes provides additional support to check the health of applications running within PODs and take necessary actions through Liveness and Readiness Probes.

**Case6: Autoscaling:**

Kubernetes is designed to dynamically scale containerized applications. Two primary scaling strategies in Kubernetes are:

Scaling workloads – adding or removing containers (Pods) in the cluster.

Scaling the underlying cluster infrastructure – adding or removing nodes (servers) in the cluster.

To clarify:


**For the cluster infrastructure:
**

Horizontal scaling: Add more nodes to the cluster.

Vertical scaling: Increase resources (CPU, memory) on existing nodes.

**For workloads:**

**Horizontal scaling:** Create more Pods.

**Vertical scaling:** Increase resource limits and requests for existing Pods.


There are two approaches to scaling in Kubernetes: manual and automated.

**Manual vs. Automated Scaling**

Manual scaling and automated scaling both have their place. Manual scaling involves direct intervention and command execution, while automated scaling leverages Kubernetes controllers for dynamic adjustments.

Automated Scaling
Automated scaling in Kubernetes simplifies operations:


**Cluster Infrastructure:**
Managed by the Kubernetes Cluster Autoscaler.


**Workload Horizontal Scaling:**
Managed by the Horizontal Pod Autoscaler (HPA).


**Workload Vertical Scaling:**
Managed by the Vertical Pod Autoscaler (VPA).

**Case6: Cluster Upgrade Process Overview**


Consider a production cluster with master and worker nodes running version 1.10. The upgrade process generally involves two major steps:

**Upgrading the worker nodes.
**
During the master node upgrade, control plane components (such as the API server, scheduler, and controller managers) experience a brief interruption. Although management functionality (like kubectl commands or scaling deployments) is paused, the worker nodes continue to run and deliver applications. However, keep in mind that if any pods fail during this period, they might not be restarted automatically. Once the master upgrade is complete, normal control plane operations resume.


After the master nodes are upgraded (for example, moving from version 1.10 to 1.11 while the worker nodes are still at 1.10), the next step is to upgrade the worker nodes. There are several strategies for this:


Upgrade all worker nodes simultaneously (which may result in downtime).


Upgrade one worker node at a time, allowing workloads to be shifted and ensuring continuous service.

Add new nodes with the updated software version, migrate workloads to these new nodes, and then decommission the older nodes.


**Case07: CRDs - Custom Resource Definitions**

CRDs allow you to define your own custom resources, extending the Kubernetes API to fit your specific needs.

**Why Use CRDs?**

CRDs are incredibly powerful because they enable you to represent and manage application-specific resources in a Kubernetes-native way. Here are some reasons why you might want to use CRDs:

**Abstraction: **
CRDs allow you to abstract away complex logic into custom resources, making it easier to manage and interact with your applications.


**Consistency: **
By defining custom resources, you ensure that your applications are consistently managed across different environments.


**Automation:**
CRDs enable automation by allowing you to define custom controllers that can watch and reconcile the state of custom resources.


**About Kustomize**

Kustomize provides a scalable solution to avoid excessive duplication. Instead of maintaining separate configurations for each environment, you can create a single Base configuration and apply environment-specific Overlays for adjustments.

Kustomize effectively addresses the challenges of managing configurations across multiple environments by allowing you to maintain a single Base configuration and apply minimal, environment-specific Overlays. This strategy ensures consistency, reduces maintenance overhead, and scales well as your Kubernetes deployments grow.

**Key Takeaways**

Kustomize requires a kustomization.yaml file that lists the resources to manage and the transformations to apply.
The kustomize build command processes these resource files and outputs the final configuration without deploying it.


Additional steps, such as piping the output to kubectl apply, are necessary to deploy the resources to your Kubernetes cluster.
By understanding and using the kustomization.yaml file properly, you can efficiently manage and transform your Kubernetes resources using Kustomize.


## Overlays:

Overlays in Kustomize allow you to customize a base Kubernetes configuration on a per-environment basis. This method is particularly useful for environments such as development, staging, and production, where you need to apply environment-specific adjustments to shared configurations.

<img width="603" height="680" alt="Screenshot 2025-11-09 at 10 30 24 AM" src="https://github.com/user-attachments/assets/6186cfef-2444-4dad-97dd-b56be65c1ed8" />


**Kustomize projects are typically organized into two main sections:**

Base Configuration: Contains all shared and default Kubernetes resource definitions.
Overlay Directories: Each environment (e.g., dev, stg, prod) has its own overlay folder with patches to modify the base configuration as needed.

**Summary**
**Overlays in Kustomize enable you to:**

Import and reuse a base configuration containing shared resources.
Apply environment-specific patches to adjust base resources such as replica counts.
Introduce new resources within an overlay without affecting the base configuration.

This approach helps maintain a clean separation between shared configurations and environment-specific customizations while taking full advantage of Kustomize's powerful features for managing Kubernetes deployments.



<img width="943" height="613" alt="Screenshot 2026-12-30 at 4 45 23 PM" src="https://github.com/user-attachments/assets/7459cd94-3379-48f0-82c1-586ca8a7c0b2" />
<img width="937" height="546" alt="Screenshot 2026-12-30 at 5 08 30 PM" src="https://github.com/user-attachments/assets/6ac385fa-5f77-4cc5-99d5-6b6c6cde7662" />
<img width="1421" height="733" alt="Screenshot 2026-12-30 at 5 11 11 PM" src="https://github.com/user-attachments/assets/e3d2be3d-be26-4111-9639-7af535408d4a" />
<img width="950" height="391" alt="Screenshot 2026-12-30 at 5 11 26 PM" src="https://github.com/user-attachments/assets/f95446a3-fd8d-4ee7-ba19-ffe10fb7cbdd" />
<img width="955" height="386" alt="Screenshot 2026-12-30 at 5 27 39 PM" src="https://github.com/user-attachments/assets/e8cc94fe-d242-4b04-a144-4d0df51d4da9" />
<img width="1068" height="360" alt="Screenshot 2026-12-30 at 5 31 18 PM" src="https://github.com/user-attachments/assets/ae0d13a9-8bde-49fa-9cb8-3304b245f143" />
<img width="947" height="398" alt="Screenshot 2026-12-30 at 5 31 44 PM" src="https://github.com/user-attachments/assets/c505950a-53f5-4b0c-ae06-c9542c051a1b" />
<img width="637" height="406" alt="Screenshot 2026-12-30 at 5 32 59 PM" src="https://github.com/user-attachments/assets/a9d1d81c-d964-419c-8c70-5d939b4b3f6f" />
<img width="496" height="574" alt="Screenshot 2026-12-30 at 5 33 50 PM" src="https://github.com/user-attachments/assets/4622bfe7-117a-4861-b2f7-65f22b40a049" />
<img width="862" height="633" alt="Screenshot 2026-12-30 at 5 34 31 PM" src="https://github.com/user-attachments/assets/b27d35f6-568a-49b2-aca1-e299a673b3e3" />
<img width="1128" height="529" alt="Screenshot 2026-12-30 at 5 35 10 PM" src="https://github.com/user-attachments/assets/2bc50b31-ef2f-469c-afc9-62be2b673fd0" />
<img width="583" height="637" alt="Screenshot 2026-12-30 at 5 36 04 PM" src="https://github.com/user-attachments/assets/883c9244-eea5-43f7-9d0b-55c5ad213d2a" />
<img width="1075" height="351" alt="Screenshot 2026-12-30 at 5 36 20 PM" src="https://github.com/user-attachments/assets/06e0adc3-15bd-4473-b968-fa3c007ffad3" />
<img width="1069" height="314" alt="Screenshot 2026-12-30 at 5 37 05 PM" src="https://github.com/user-attachments/assets/384e26d9-aa71-484f-a694-778081ef077d" />






