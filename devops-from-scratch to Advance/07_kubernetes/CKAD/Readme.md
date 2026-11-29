# **CKAD Certification Roadmap – Certified Kubernetes Application Developer**

The **CKAD (Certified Kubernetes Application Developer)** certification is designed for developers who want to demonstrate practical skills in deploying, configuring, troubleshooting, and managing applications running on Kubernetes.

My recommendation is to prepare using a **60% hands-on + 25% scenario-based practice + 15% theory** approach.

## **1. CKAD exam overview**

| Item             | Details                                    |
| ---------------- | ------------------------------------------ |
| Certification    | Certified Kubernetes Application Developer |
| Provider         | CNCF / Linux Foundation                    |
| Exam type        | Performance-based practical exam           |
| Duration         | 2 hours                                    |
| Questions        | Multiple hands-on tasks                    |
| Passing score    | 66%                                        |
| Exam environment | Command-line terminal                      |
| Focus            | Kubernetes application development         |

The exam tests your ability to perform Kubernetes tasks, not simply answer multiple-choice questions.

## **2. Complete CKAD syllabus**

The following domains are based on the current CNCF/Linux Foundation curriculum.&#x20;


**Exam domain distribution**

Application Environment, Configuration & Security

**25%**

Application Design & Build

**20%**

Application Deployment

**20%**

Services & Networking

**20%**

Observability & Maintenance

**15%**

### **Module 1: Application Design and Build – 20%**

Topics:

1. Container images
   - Dockerfile
   - Build and modify images
   - Image tags and registries
2. Kubernetes workload resources
   - Pods
   - Deployments
   - DaemonSets
   - Jobs
   - CronJobs
3. Multi-container Pods
   - Sidecar containers
   - Init containers
   - Shared volumes
4. Storage
   - Persistent Volumes
   - Persistent Volume Claims
   - Ephemeral volumes

**Hands-on exercises:**

- Build a Docker image and deploy it.
- Create a Job and CronJob.
- Create a Pod with two containers.
- Configure a shared emptyDir volume.
- Create a PVC and mount it inside a Pod.

### **Module 2: Application Deployment – 20%**

Topics:

1. Deployment management
2. Rolling updates
3. Rollback and rollout history
4. Scaling applications
5. Blue-green deployment
6. Canary deployment
7. Helm
   - Helm repositories
   - Helm install
   - Helm upgrade
   - Helm rollback
8. Kustomize

**Hands-on exercises:**

- Deploy NGINX using Deployment.
- Update an application image.
- Roll back a Deployment.
- Implement blue-green deployment.
- Deploy an application using Helm.
- Customize manifests using Kustomize.

### **Module 3: Application Observability and Maintenance – 15%**

Topics:

1. Application logs
2. Container logs
3. Liveness probes
4. Readiness probes
5. Startup probes
6. Debugging applications
7. Kubernetes API deprecations
8. Monitoring using kubectl

**Hands-on exercises:**

- Configure all three types of probes.
- Debug CrashLoopBackOff.
- Debug ImagePullBackOff.
- Check logs of previous containers.
- Use kubectl describe and kubectl get events.
- Troubleshoot application failures.

### **Module 4: Application Environment, Configuration and Security – 25%**

This is the highest-weighted domain.

Topics:

1. ConfigMaps
2. Secrets
3. Environment variables
4. Resource requests and limits
5. ResourceQuota
6. LimitRange
7. ServiceAccounts
8. SecurityContext
9. Linux capabilities
10. Authentication and authorization basics
11. Admission control
12. Custom Resource Definitions (CRDs)
13. Operators

**Hands-on exercises:**

- Create ConfigMap and inject it into a container.
- Create Secret and mount it as a volume.
- Configure CPU and memory requests/limits.
- Create ResourceQuota.
- Configure a ServiceAccount.
- Run a container as a non-root user.
- Explore CRDs and custom resources.

### **Module 5: Services and Networking – 20%**

Topics:

1. ClusterIP Service
2. NodePort Service
3. Service discovery
4. DNS resolution
5. Ingress
6. NetworkPolicies
7. Application connectivity troubleshooting

**Hands-on exercises:**

- Expose an application using ClusterIP.
- Create NodePort Service.
- Configure Ingress.
- Configure NetworkPolicy.
- Troubleshoot service connectivity.
- Test communication between two Pods.

