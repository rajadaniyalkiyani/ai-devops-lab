# Kubernetes for Beginners

Hello, and welcome! If Kubernetes sounds scary, don't worry. It felt that way to many of us at the start. Let's learn it one small step at a time.

## What is Kubernetes?

Kubernetes is a free, open-source tool that **runs and manages containers** for you.

A **container** is like a lunch box. It holds your app and everything the app needs. So the app runs the same way on any computer.

One container is easy to manage. But what if you have hundreds? Who starts them? Who restarts them when they break? **Kubernetes does.**

## Where does the name come from?

"Kubernetes" is a **Greek** word. It means **helmsman** or **pilot**, the person who steers a ship.

That is why the logo is a ship's wheel. Containers are like cargo, and Kubernetes steers the ship.

People also write it as **K8s**, because there are 8 letters between the "K" and the "s".

Google created Kubernetes, using ideas from its own system called **Borg**. Google shared it with the world in 2014. Today the **Cloud Native Computing Foundation (CNCF)** looks after it.

## Why is it important?

- **Self-healing:** if a container crashes, Kubernetes starts it again.
- **Scaling:** more visitors? You can run more copies of your app.
- **Load balancing:** it shares the traffic between those copies.
- **Easy updates:** you can update your app with little or no downtime.
- **Runs almost anywhere:** on your own servers or in the cloud.

## A simple picture

Think of a restaurant:

- The **cluster** is the whole restaurant.
- The **control plane** is the manager, who makes the decisions.
- The **worker nodes** are the kitchens, where the work happens.
- The **pods** are the plates that hold the food.

```
                 Cluster
   +-------------------------------+
   |   Control Plane (Master Node) |
   +-------------------------------+
          |                 |
   +-------------+   +-------------+
   | Worker Node |   | Worker Node |
   |  [Pod][Pod] |   |  [Pod][Pod] |
   +-------------+   +-------------+
```

## Important words

### The big parts

| Word | Simple meaning |
|---|---|
| **Cluster** | A group of computers working together |
| **Node** | One computer in the cluster (real or virtual) |
| **Control plane (master node)** | The brain. It manages the cluster |
| **Worker node** | The computer that usually runs your apps |

### Inside the control plane

| Word | Simple meaning |
|---|---|
| **API server** | The front door. All requests go through it |
| **etcd** | The memory. It stores the cluster's data |
| **Scheduler** | Picks a node for each new pod |
| **Controller manager** | Keeps checking that things are as you asked |

### Inside each node

| Word | Simple meaning |
|---|---|
| **kubelet** | A helper that makes sure containers are running |
| **kube-proxy** | Helps network traffic reach the right pod |
| **Container runtime** | The software that runs containers, such as containerd |

### Things you will create

| Word | Simple meaning |
|---|---|
| **Pod** | The smallest unit. It holds one or more containers |
| **ReplicaSet** | Keeps the right number of pod copies running |
| **Deployment** | Manages ReplicaSets and updates your app |
| **Service** | A fixed address to reach your pods |
| **Namespace** | A folder-like space to keep things organized |
| **ConfigMap** | Stores normal settings |
| **Secret** | Stores private data, like passwords (not encrypted by default) |
| **Volume** | Storage that containers in a pod can use |
| **PersistentVolume (PV)** | Storage that stays even after a pod is deleted |
| **PersistentVolumeClaim (PVC)** | A request for storage |
| **Ingress** | Rules that send web traffic to services (needs an ingress controller) |

### Tools

| Word | Simple meaning |
|---|---|
| **kubectl** | The command you use to talk to the cluster |
| **kubeadm** | A tool to set up a cluster |
| **Minikube** | A small cluster on your own computer, for practice |
| **CNI plugin** | Gives pods a network, such as Flannel |
| **YAML file** | A text file where you describe what you want |

## The big idea

You tell Kubernetes **what you want**, for example "run 3 copies of my app".

Kubernetes works to **make it happen** and keep it that way. If one copy stops, it creates a new one.

## Try it yourself

```bash
kubectl create deployment my-app --image=nginx
kubectl scale deployment my-app --replicas=3
kubectl get pods
```

You should see 3 pods. Delete one and check again. A new one appears!

To build your own cluster, read the [Command Cheat Sheet](<Kubernetes (kubeadm) Command Cheat Sheet.md>).

## A friendly tip

You will see errors. That is normal. Read the message slowly, fix one thing, and try again. Every error teaches you something.

**Happy learning!**
