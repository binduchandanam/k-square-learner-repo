# Day 2 Field Report: ClaimDesk Deployment and Failure Testing on AWS EKS

## 1. Summary for Ramesh

Ramesh, today I worked on deploying and testing the ClaimDesk application on Amazon EKS using Kubernetes. I configured the Kubernetes resources required for the application and PostgreSQL database, including ConfigMaps, Secrets, Deployments and Services.

I deployed ClaimDesk using the Docker image stored in Amazon ECR and verified application connectivity through Kubernetes port forwarding. I accessed the health endpoint from my terminal and received an HTTP 200 OK response with `{"status":"ok"}`, confirming that the application was responding successfully.

I also performed failure experiments by deleting an application pod and the PostgreSQL pod. I observed Kubernetes attempting to recreate the deleted pods. During the application pod experiment, some replacement pods remained Pending because of worker node capacity limitations. The database experiment helped me understand the limitations of using temporary `emptyDir` storage for PostgreSQL.

## 2. What I did

### Job A: Getting ClaimDesk running inside Kubernetes

- **What I configured:** I created and applied Kubernetes manifests for the application configuration, PostgreSQL database and ClaimDesk Deployment.
- **Why it matters to Meridian:** Kubernetes allows the application to run as managed workloads instead of depending on manually managed containers. The Deployment was configured with two desired ClaimDesk replicas, allowing Kubernetes to maintain the required application instances.
- **How I configured it:** I used a ConfigMap for the non-sensitive application environment configuration and a Secret for the database connection information. The ClaimDesk Deployment referenced these values through environment variables.
- **Application image:** I used the Docker image already stored in Amazon ECR:

`123329680452.dkr.ecr.ap-southeast-2.amazonaws.com/vilas-nginx:latest`

- **Commands I used:**

```bash
kubectl apply -f k8s/config.yaml
kubectl apply -f k8s/postgres.yaml
kubectl apply -f k8s/app.yaml

kubectl get deployments
kubectl get pods -o wide
kubectl get services
```

These commands helped me deploy the resources and inspect their status in the EKS cluster.

### Job B: Checking whether ClaimDesk actually responds

- **What I tested:** I used Kubernetes port forwarding to access ClaimDesk from the EC2 environment.
- **Why it matters to Meridian:** A Deployment showing that containers are running does not necessarily prove that the application is accessible. Testing an actual endpoint helps verify application connectivity.
- **Command I used:**

```bash
kubectl port-forward svc/claimdesk 8080:80
```

I then opened another terminal and checked the health endpoint:

```bash
curl http://localhost:8080/health
```

- **What I received:**

```json
{"status":"ok"}
```

This confirmed that the health endpoint was responding successfully through the Kubernetes Service.

I also prepared a Python virtual environment because the database seed script required the `httpx` package. The system Python environment restricted direct package installation, so I used an isolated environment instead.

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install httpx
```

I then prepared to execute the seed script:

```bash
python scripts/seed.py http://localhost:8080
```

The claims endpoint used for verification was:

```bash
curl http://localhost:8080/claims
```

The seed and claims-data verification should be treated separately from the successful health check; the health response alone does not confirm that sample claim records were inserted successfully.

### Job C: What happens when an application pod disappears?

- **What I tested:** I deleted an existing ClaimDesk application pod to understand how Kubernetes handles pod failure.
- **Command I used:**

```bash
kubectl delete pod <claimdesk-pod-name>
```

I then checked the pods again:

```bash
kubectl get pods -o wide
```

- **What I observed:** Kubernetes detected that the application pod had been deleted and attempted to create a replacement pod through the ReplicaSet.
- **Why it matters to Meridian:** If an application pod disappears, Kubernetes can automatically attempt to maintain the required number of replicas. This reduces the need for manually recreating every application pod.

However, some replacement pods remained in the Pending state because of worker node capacity limitations.

I learned that Kubernetes creating a replacement pod and successfully scheduling that pod are two different things. The ReplicaSet can request a replacement, but the scheduler still needs a worker node with sufficient available capacity.

### Job D: What happens when the PostgreSQL pod disappears?

- **What I tested:** I deleted the PostgreSQL pod and examined how its replacement affected database storage.
- **Command I used:**

```bash
kubectl delete pod <postgres-pod-name>
kubectl get pods -o wide
```

- **What I discovered:** The PostgreSQL manifest used an `emptyDir` volume mounted at `/var/lib/postgresql/data`.
- **Why it matters to Meridian:** Database records must be protected even when a pod is deleted or recreated. An `emptyDir` volume is temporary and its contents are removed when the pod is deleted.

A replacement PostgreSQL pod can be created, but it does not automatically recover the records stored in the previous pod's temporary volume.

For a production database, I would recommend evaluating PersistentVolumes and PersistentVolumeClaims, with an appropriate AWS storage solution such as Amazon EBS, so that database data can survive pod replacement when correctly configured.

## 3. One risk I see

A major risk is the limited worker node capacity in the EKS cluster.

During the application failure experiment, Kubernetes attempted to create replacement pods, but some remained Pending because the available worker nodes could not accommodate additional pods.

This means that automatic pod recreation does not guarantee that the application will immediately return to its desired replica count.

Another important risk is database data loss. The PostgreSQL deployment used `emptyDir`, which does not provide durable storage across pod deletion.

Before using this architecture for a real client, I would check:

- Whether the worker node group has sufficient capacity for application and system workloads.
- Whether pod resource requests and limits are configured appropriately.
- Whether PostgreSQL uses persistent storage.
- Whether database backups and recovery procedures are available.
- Whether a database recovery test has been performed.

## 4. How I used AI

- **The most useful question I asked, and what I learned:** I used AI to understand how Kubernetes Deployments, ReplicaSets and Services work together. I learned that a Deployment maintains the desired application state through ReplicaSets, while Services provide a stable endpoint for accessing application pods.
- **One thing AI explained that I checked in my own terminal:** I checked whether Kubernetes would automatically recreate a deleted ClaimDesk pod. After deleting the pod, I ran `kubectl get pods -o wide` and observed Kubernetes attempting to create a replacement. This helped me understand self-healing through an actual experiment.
- **Another concept I verified:** I examined the PostgreSQL manifest and its `emptyDir` storage configuration. This helped me understand why recreating a database pod does not necessarily preserve its previous data.

## 5. One problem I hit

The main issue I encountered was that some replacement ClaimDesk pods remained in the Pending state.

I initially expected Kubernetes to recreate the deleted pod and immediately bring the Deployment back to its desired replica count. However, the cluster had limited worker node pod capacity.

I inspected the worker nodes and pod status using:

```bash
kubectl describe nodes
kubectl get pods -o wide
kubectl describe pod <pod-name>
```

The scheduler reported:

```text
0/3 nodes are available: 3 Too many pods.
```

This helped me identify the scheduling limitation rather than treating it as an application image or configuration problem.

I also faced a Python dependency issue while preparing the seed script. The `httpx` package was missing, and the system Python environment did not allow direct package installation. I resolved the environment setup by creating a virtual environment and installing the dependency inside it.

## 6. What I learned

- Kubernetes Deployments help maintain the desired number of application replicas.
- ReplicaSets create replacement pods when managed pods are deleted.
- Services provide stable access to application pods.
- ConfigMaps and Secrets help separate configuration from application images.
- Port forwarding allows local access to applications running inside a Kubernetes cluster.
- Health endpoint testing helps verify application availability.
- Pod recreation and successful pod scheduling are different operations.
- Worker node capacity can affect application availability.
- `emptyDir` provides temporary storage and is not suitable for durable database data.
- Persistent storage and backups are important for protecting database records.

## 7. Final Outcome

By the end of Day 2, I had configured the Kubernetes resources for ClaimDesk and PostgreSQL, deployed the application using the ECR image and verified the health endpoint through port forwarding.

I also performed application and database pod failure experiments. These helped me understand Kubernetes self-healing, ReplicaSet behaviour, scheduling limitations and database storage persistence.

The most important learning was that recreating an application or database pod is not the same as guaranteeing application availability or recovering stored data. Both infrastructure capacity and storage design need to be considered when deploying an application for real-world use.