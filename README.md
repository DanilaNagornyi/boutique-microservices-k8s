<p align="center">
<img src="/src/frontend/static/icons/Hipster_HeroLogoMaroon.svg" width="300" alt="Online Boutique" />
</p>

![Continuous Integration](https://github.com/GoogleCloudPlatform/microservices-demo/workflows/Continuous%20Integration%20-%20Main/Release/badge.svg)
![Kubernetes](https://img.shields.io/badge/kubernetes-v1.24+-326ce5?logo=kubernetes&logoColor=white)
![Go](https://img.shields.io/badge/Go-00ADD8?logo=go&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![gRPC](https://img.shields.io/badge/gRPC-4285F4?logo=google&logoColor=white)
![DigitalOcean](https://img.shields.io/badge/DigitalOcean-0080FF?logo=digitalocean&logoColor=white)

**Online Boutique** is a cloud-first microservices demo application.
Online Boutique consists of an 11-tier microservices application. The application is a
web-based e-commerce app where users can browse items,
add them to the cart, and purchase them.

Google uses this application to demonstrate the use of technologies like
Kubernetes, GKE, Istio, Stackdriver, and gRPC. This application
works on **any Kubernetes cluster** (GKE, EKS, AKS, DigitalOcean, Minikube). It's **easy to deploy with little to no configuration**.

> 💡 **Perfect for learning:** This project is ideal for understanding microservices architecture, Kubernetes deployments, and cloud-native application patterns.

If you're using this demo, please **★Star** this repository to show your interest!

**Note to Googlers (Google employees):** Please fill out the form at [go/microservices-demo](http://go/microservices-demo).

## Screenshots

| Home Page                                                                                                         | Checkout Screen                                                                                                    |
| ----------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------ |
| [![Screenshot of store homepage](/docs/img/online-boutique-frontend-1.png)](/docs/img/online-boutique-frontend-1.png) | [![Screenshot of checkout screen](/docs/img/online-boutique-frontend-2.png)](/docs/img/online-boutique-frontend-2.png) |

## 🚀 Quick Start Options

Choose your preferred Kubernetes platform:

| Platform | Best For | Setup Time | Cost |
|----------|----------|------------|------|
| **DigitalOcean** | Learning, Testing, Cost-effective | ~5 min | ~$12/month for 3 nodes |
| **GKE** | Production, Google Cloud integration | ~5 min | ~$75/month (standard cluster) |
| **Minikube/Kind** | Local development | ~2 min | Free (local) |
| **EKS/AKS** | AWS/Azure integration | ~10 min | Varies by region |

---

## Quickstart (DigitalOcean Kubernetes)

👉 **Recommended for learners and cost-conscious deployments**

### Prerequisites

- [DigitalOcean account](https://www.digitalocean.com/) (use referral for $200 free credit)
- [doctl CLI](https://docs.digitalocean.com/reference/doctl/how-to/install/) installed
- `kubectl` installed
- `git` installed

### Step-by-Step Deployment

1. **Clone the repository**

   ```bash
   git clone https://github.com/GoogleCloudPlatform/microservices-demo
   cd microservices-demo/
   ```

2. **Create a DigitalOcean Kubernetes cluster**

   ```bash
   # Authenticate with DigitalOcean
   doctl auth init
   
   # Create cluster (3 nodes, 2GB RAM each)
   doctl kubernetes cluster create online-boutique \
     --region sgp1 \
     --node-pool "name=worker-pool;size=s-2vcpu-2gb;count=3" \
     --auto-upgrade=true
   ```

   This creates a cluster in Singapore region. Available regions: `nyc1`, `sfo3`, `sgp1`, `lon1`, `fra1`, `ams3`, `tor1`, `blr1`.

3. **Configure kubectl**

   ```bash
   # doctl automatically configures kubectl
   kubectl cluster-info
   kubectl get nodes
   ```

   You should see 3 nodes in `Ready` state.

4. **Deploy Online Boutique**

   ```bash
   kubectl apply -f ./release/kubernetes-manifests.yaml
   ```

5. **Wait for pods to be ready**

   ```bash
   kubectl get pods -w
   ```

   After 2-3 minutes, all pods should be in `Running` state. Press `Ctrl+C` to stop watching.

6. **Access the application**

   DigitalOcean automatically provisions a LoadBalancer:

   ```bash
   kubectl get service frontend-external
   ```

   Get the external IP:

   ```bash
   EXTERNAL_IP=$(kubectl get service frontend-external -o jsonpath='{.status.loadBalancer.ingress[0].ip}')
   echo "Online Boutique URL: http://$EXTERNAL_IP"
   ```

   Visit the URL in your browser! 🎉

7. **Monitor your application**

   ```bash
   # Check all services
   kubectl get services
   
   # Check pod logs
   kubectl logs -l app=frontend
   
   # Check resource usage
   kubectl top nodes
   kubectl top pods
   ```

8. **Cleanup (when done)**

   ```bash
   # Delete the application
   kubectl delete -f ./release/kubernetes-manifests.yaml
   
   # Delete the cluster
   doctl kubernetes cluster delete online-boutique
   ```

   ⚠️ **Important:** Delete the cluster to avoid ongoing charges!

### Cost Optimization Tips

- Use smaller nodes during learning: `s-2vcpu-2gb` ($24/month per node)
- Scale down when not in use: `kubectl scale deployment --all --replicas=0`
- Use spot instances (if available) for non-production
- Delete LoadBalancer when testing: `kubectl delete service frontend-external`

---

## Interactive quickstart (GKE)

[![Open in Cloud Shell](https://gstatic.com/cloudssh/images/open-btn.svg)](https://ssh.cloud.google.com/cloudshell/editor?cloudshell_git_repo=https%3A%2F%2Fgithub.com%2FGoogleCloudPlatform%2Fmicroservices-demo&shellonly=true&cloudshell_image=gcr.io/ds-artifacts-cloudshell/deploystack_custom_image)

## Quickstart (GKE)

1. Ensure you have the following requirements:
   - [Google Cloud project](https://cloud.google.com/resource-manager/docs/creating-managing-projects#creating_a_project).
   - Shell environment with `gcloud`, `git`, and `kubectl`.

2. Clone the repository.

   ```sh
   git clone https://github.com/GoogleCloudPlatform/microservices-demo
   cd microservices-demo/
   ```

3. Set the Google Cloud project and region and ensure the Google Kubernetes Engine API is enabled.

   ```sh
   export PROJECT_ID=<PROJECT_ID>
   export REGION=us-central1
   gcloud services enable container.googleapis.com \
     --project=${PROJECT_ID}
   ```

   Substitute `<PROJECT_ID>` with the ID of your Google Cloud project.

4. Create a GKE cluster and get the credentials for it.

   ```sh
   gcloud container clusters create-auto online-boutique \
     --project=${PROJECT_ID} --region=${REGION}
   ```

   Creating the cluster may take a few minutes.

5. Deploy Online Boutique to the cluster.

   ```sh
   kubectl apply -f ./release/kubernetes-manifests.yaml
   ```

6. Wait for the pods to be ready.

   ```sh
   kubectl get pods
   ```

   After a few minutes, you should see the Pods in a `Running` state:

   ```
   NAME                                     READY   STATUS    RESTARTS   AGE
   adservice-76bdd69666-ckc5j               1/1     Running   0          2m58s
   cartservice-66d497c6b7-dp5jr             1/1     Running   0          2m59s
   checkoutservice-666c784bd6-4jd22         1/1     Running   0          3m1s
   currencyservice-5d5d496984-4jmd7         1/1     Running   0          2m59s
   emailservice-667457d9d6-75jcq            1/1     Running   0          3m2s
   frontend-6b8d69b9fb-wjqdg                1/1     Running   0          3m1s
   loadgenerator-665b5cd444-gwqdq           1/1     Running   0          3m
   paymentservice-68596d6dd6-bf6bv          1/1     Running   0          3m
   productcatalogservice-557d474574-888kr   1/1     Running   0          3m
   recommendationservice-69c56b74d4-7z8r5   1/1     Running   0          3m1s
   redis-cart-5f59546cdd-5jnqf              1/1     Running   0          2m58s
   shippingservice-6ccc89f8fd-v686r         1/1     Running   0          2m58s
   ```

7. Access the web frontend in a browser using the frontend's external IP.

   ```sh
   kubectl get service frontend-external | awk '{print $4}'
   ```

   Visit `http://EXTERNAL_IP` in a web browser to access your instance of Online Boutique.

8. Once you are done with it, delete the GKE cluster.

   ```sh
   gcloud container clusters delete online-boutique \
     --project=${PROJECT_ID} --region=${REGION}
   ```

   Deleting the cluster may take a few minutes.

## Use Terraform to provision a GKE cluster and deploy Online Boutique

The [`/terraform` folder](/terraform) contains instructions for using [Terraform](https://www.terraform.io/intro) to replicate the steps from [**Quickstart (GKE)**](#quickstart-gke) above.

## Other deployment variations

- **Istio/Anthos Service Mesh**: [See these instructions.](/kustomize/components/service-mesh-istio/README.md)
- **non-GKE clusters (Minikube, Kind)**: see the [Development Guide](/docs/development-guide.md)

## Deploy Online Boutique variations with Kustomize

The [`/kustomize` folder](/kustomize) contains instructions for customizing the deployment of Online Boutique with different variations such as:
* integrating with [Google Cloud Operations](/kustomize/components/google-cloud-operations/)
* replacing the in-cluster Redis cache with [Google Cloud Memorystore (Redis)](/kustomize/components/memorystore), [AlloyDB](/kustomize/components/alloydb) or [Google Cloud Spanner](/kustomize/components/spanner)
* etc.

## Architecture

**Online Boutique** is composed of 11 microservices written in different
languages that talk to each other over gRPC.

[![Architecture of
microservices](/docs/img/architecture-diagram.png)](/docs/img/architecture-diagram.png)

Find **Protocol Buffers Descriptions** at the [`./protos` directory](/protos).

| Service                                              | Language      | Description                                                                                                                       |
| ---------------------------------------------------- | ------------- | --------------------------------------------------------------------------------------------------------------------------------- |
| [frontend](/src/frontend)                           | Go            | Exposes an HTTP server to serve the website. Does not require signup/login and generates session IDs for all users automatically. |
| [cartservice](/src/cartservice)                     | C#            | Stores the items in the user's shopping cart in Redis and retrieves it.                                                           |
| [productcatalogservice](/src/productcatalogservice) | Go            | Provides the list of products from a JSON file and ability to search products and get individual products.                        |
| [currencyservice](/src/currencyservice)             | Node.js       | Converts one money amount to another currency. Uses real values fetched from European Central Bank. It's the highest QPS service. |
| [paymentservice](/src/paymentservice)               | Node.js       | Charges the given credit card info (mock) with the given amount and returns a transaction ID.                                     |
| [shippingservice](/src/shippingservice)             | Go            | Gives shipping cost estimates based on the shopping cart. Ships items to the given address (mock)                                 |
| [emailservice](/src/emailservice)                   | Python        | Sends users an order confirmation email (mock).                                                                                   |
| [checkoutservice](/src/checkoutservice)             | Go            | Retrieves user cart, prepares order and orchestrates the payment, shipping and the email notification.                            |
| [recommendationservice](/src/recommendationservice) | Python        | Recommends other products based on what's given in the cart.                                                                      |
| [adservice](/src/adservice)                         | Java          | Provides text ads based on given context words.                                                                                   |
| [loadgenerator](/src/loadgenerator)                 | Python/Locust | Continuously sends requests imitating realistic user shopping flows to the frontend.                                              |

## Features

- **[Kubernetes](https://kubernetes.io)/[GKE](https://cloud.google.com/kubernetes-engine/):**
  The app is designed to run on Kubernetes (both locally on "Docker for
  Desktop", as well as on the cloud with GKE).
- **[gRPC](https://grpc.io):** Microservices use a high volume of gRPC calls to
  communicate to each other.
- **[Istio](https://istio.io):** Application works on Istio service mesh.
- **[Cloud Operations (Stackdriver)](https://cloud.google.com/products/operations):** Many services
  are instrumented with **Profiling** and **Tracing**. In
  addition to these, using Istio enables features like Request/Response
  **Metrics** and **Context Graph** out of the box. When it is running out of
  Google Cloud, this code path remains inactive.
- **[Skaffold](https://skaffold.dev):** Application
  is deployed to Kubernetes with a single command using Skaffold.
- **Synthetic Load Generation:** The application demo comes with a background
  job that creates realistic usage patterns on the website using
  [Locust](https://locust.io/) load generator.

## Development

See the [Development guide](/docs/development-guide.md) to learn how to run and develop this app locally.

---

## 🛠️ Troubleshooting

### Common Issues

#### Pods stuck in `Pending` or `ImagePullBackOff`

```bash
# Check pod details
kubectl describe pod <pod-name>

# Check events
kubectl get events --sort-by='.lastTimestamp'
```

**Possible causes:**
- Insufficient cluster resources (CPU/Memory)
- Image pull issues (check image registry)
- Node not ready

**Solutions:**
- Scale up cluster nodes: `doctl kubernetes cluster node-pool update <cluster-id> <pool-id> --count=4`
- Check node status: `kubectl get nodes`
- Verify image availability

#### LoadBalancer service stuck in `Pending`

```bash
kubectl get service frontend-external
```

If `EXTERNAL-IP` shows `<pending>` for >5 minutes:

**On DigitalOcean:**
- Check if LoadBalancer quota is reached in your account
- Verify cluster has proper permissions
- Try recreating the service: `kubectl delete service frontend-external && kubectl apply -f release/kubernetes-manifests.yaml`

#### Application not accessible via external IP

```bash
# Check if LoadBalancer is provisioned
kubectl get service frontend-external -o wide

# Check pod status
kubectl get pods | grep frontend

# Check pod logs
kubectl logs -l app=frontend --tail=50
```

**Common fixes:**
- Wait 2-3 minutes for LoadBalancer provisioning
- Check firewall rules (DigitalOcean Firewall settings)
- Verify frontend pod is running: `kubectl get pods -l app=frontend`

#### High resource usage / OOMKilled pods

```bash
# Check resource usage
kubectl top pods
kubectl top nodes

# Check pod restarts
kubectl get pods
```

**Solutions:**
- Increase node size: Use `s-2vcpu-4gb` or larger
- Add more nodes to cluster
- Adjust resource limits in manifests

#### Redis connection errors

```bash
# Check redis-cart pod
kubectl logs -l app=redis-cart

# Check cartservice logs
kubectl logs -l app=cartservice
```

**Solutions:**
- Restart redis pod: `kubectl delete pod -l app=redis-cart`
- Verify service: `kubectl get service redis-cart`

### Debugging Commands

```bash
# Get all resources
kubectl get all

# Describe specific resource
kubectl describe pod <pod-name>
kubectl describe service <service-name>

# Get logs from all containers in a pod
kubectl logs <pod-name> --all-containers=true

# Execute commands in a pod
kubectl exec -it <pod-name> -- /bin/sh

# Port forward for local testing
kubectl port-forward service/frontend 8080:80

# Check cluster info
kubectl cluster-info
kubectl get nodes -o wide

# Check resource quotas
kubectl describe resourcequota
```

### Performance Optimization

```bash
# Disable load generator if not needed
kubectl scale deployment loadgenerator --replicas=0

# Scale down replicas for testing
kubectl scale deployment frontend --replicas=1

# Monitor resource consumption
watch kubectl top pods
```

---

## 🎯 Learning Path

### For Beginners

1. **Start Here:**
   - Deploy on DigitalOcean using the quickstart above
   - Explore the web interface
   - Understand what each microservice does (see [Architecture](#architecture))

2. **Basic Kubernetes:**
   ```bash
   # List all pods
   kubectl get pods
   
   # Check pod logs
   kubectl logs -l app=frontend
   
   # Scale a deployment
   kubectl scale deployment frontend --replicas=3
   
   # Describe resources
   kubectl describe pod <pod-name>
   ```

3. **Service Discovery:**
   ```bash
   # List services
   kubectl get services
   
   # Test internal connectivity
   kubectl run test --rm -it --image=busybox -- wget -O- frontend:80
   ```

### Intermediate

4. **Configuration Management:**
   - Modify deployment configurations in `./kubernetes-manifests/`
   - Understand ConfigMaps and Secrets
   - Change replica counts

5. **Monitoring & Observability:**
   ```bash
   # Watch pod status
   kubectl get pods -w
   
   # Monitor resource usage
   kubectl top nodes
   kubectl top pods
   
   # Check events
   kubectl get events --sort-by='.lastTimestamp'
   ```

6. **Service Mesh (Istio):**
   - Deploy with Istio: `kubectl apply -f ./release/istio-manifests.yaml`
   - Learn about traffic management, security, observability

### Advanced

7. **Customize with Kustomize:**
   - Explore variations in `./kustomize/`
   - Learn about overlays and patches

8. **CI/CD Integration:**
   - Study `./github/workflows/` for CI examples
   - Implement automated deployments

9. **Production Patterns:**
   - Configure HPA (Horizontal Pod Autoscaling)
   - Set up monitoring with Prometheus/Grafana
   - Implement backup strategies
   - Configure network policies

### Key Concepts to Learn

- ✅ **Microservices Architecture:** How 11 services communicate via gRPC
- ✅ **Kubernetes Deployments:** Declarative application management
- ✅ **Service Discovery:** How services find each other (ClusterIP, DNS)
- ✅ **LoadBalancing:** External access via LoadBalancer service type
- ✅ **Container Orchestration:** Pod scheduling, health checks, restarts
- ✅ **Configuration:** Environment variables, ConfigMaps
- ✅ **Observability:** Logs, metrics, tracing
- ✅ **gRPC:** Modern RPC framework for microservices

---

## Demos featuring Online Boutique

- [Use Azure Redis Cache with the Online Boutique sample on AKS](https://medium.com/p/981bd98b53f8)
- [Sail Sharp, 8 tips to optimize and secure your .NET containers for Kubernetes](https://medium.com/p/c68ba253844a)
- [Deploy multi-region application with Anthos and Google cloud Spanner](https://medium.com/google-cloud/a2ea3493ed0)
- [Use Google Cloud Memorystore (Redis) with the Online Boutique sample on GKE](https://medium.com/p/82f7879a900d)
- [Use Helm to simplify the deployment of Online Boutique, with a Service Mesh, GitOps, and more!](https://medium.com/p/246119e46d53)
- [How to reduce microservices complexity with Apigee and Anthos Service Mesh](https://cloud.google.com/blog/products/application-modernization/api-management-and-service-mesh-go-together)
- [gRPC health probes with Kubernetes 1.24+](https://medium.com/p/b5bd26253a4c)
- [Use Google Cloud Spanner with the Online Boutique sample](https://medium.com/p/f7248e077339)
- [Seamlessly encrypt traffic from any apps in your Mesh to Memorystore (redis)](https://medium.com/google-cloud/64b71969318d)
- [Strengthen your app's security with Anthos Service Mesh and Anthos Config Management](https://cloud.google.com/service-mesh/docs/strengthen-app-security)
- [From edge to mesh: Exposing service mesh applications through GKE Ingress](https://cloud.google.com/architecture/exposing-service-mesh-apps-through-gke-ingress)
- [Take the first step toward SRE with Cloud Operations Sandbox](https://cloud.google.com/blog/products/operations/on-the-road-to-sre-with-cloud-operations-sandbox)
- [Deploying the Online Boutique sample application on Anthos Service Mesh](https://cloud.google.com/service-mesh/docs/onlineboutique-install-kpt)
- [Anthos Service Mesh Workshop: Lab Guide](https://codelabs.developers.google.com/codelabs/anthos-service-mesh-workshop)
- [KubeCon EU 2019 - Reinventing Networking: A Deep Dive into Istio's Multicluster Gateways - Steve Dake, Independent](https://youtu.be/-t2BfT59zJA?t=982)
- Google Cloud Next'18 SF
  - [Day 1 Keynote](https://youtu.be/vJ9OaAqfxo4?t=2416) showing GKE On-Prem
  - [Day 3 Keynote](https://youtu.be/JQPOPV_VH5w?t=815) showing Stackdriver
    APM (Tracing, Code Search, Profiler, Google Cloud Build)
  - [Introduction to Service Management with Istio](https://www.youtube.com/watch?v=wCJrdKdD6UM&feature=youtu.be&t=586)
- [Google Cloud Next'18 London – Keynote](https://youtu.be/nIq2pkNcfEI?t=3071)
  showing Stackdriver Incident Response Management

---

## 📚 Useful Resources

### Official Documentation
- [Kubernetes Documentation](https://kubernetes.io/docs/home/)
- [gRPC Documentation](https://grpc.io/docs/)
- [DigitalOcean Kubernetes](https://docs.digitalocean.com/products/kubernetes/)
- [Google Kubernetes Engine](https://cloud.google.com/kubernetes-engine/docs)

### Learning Materials
- [Kubernetes Basics Interactive Tutorial](https://kubernetes.io/docs/tutorials/kubernetes-basics/)
- [Microservices Architecture Patterns](https://microservices.io/patterns/microservices.html)
- [Understanding gRPC](https://grpc.io/docs/what-is-grpc/introduction/)
- [12 Factor App Methodology](https://12factor.net/)

### Tools
- [kubectl Cheat Sheet](https://kubernetes.io/docs/reference/kubectl/cheatsheet/)
- [k9s - Kubernetes CLI](https://k9scli.io/)
- [Lens - Kubernetes IDE](https://k8slens.dev/)
- [Stern - Multi-pod log tailing](https://github.com/stern/stern)

### Community
- [Kubernetes Slack](https://kubernetes.slack.com/)
- [DigitalOcean Community](https://www.digitalocean.com/community/tags/kubernetes)
- [CNCF Landscape](https://landscape.cncf.io/)

---

## 💬 FAQ

**Q: Can I run this on a local Kubernetes cluster?**  
A: Yes! See the [Development Guide](/docs/development-guide.md) for Minikube/Kind instructions.

**Q: How much does it cost to run on DigitalOcean?**  
A: ~$72/month for 3x s-2vcpu-2gb nodes + ~$10/month for LoadBalancer = **~$82/month**. Scale down when not in use.

**Q: What's the minimum cluster size needed?**  
A: 2 nodes with 2GB RAM each can run the application, but 3 nodes with 2GB RAM is recommended for stability.

**Q: Can I use this for production?**  
A: This is a demo application. For production, you'd need to add: authentication, proper monitoring, backup strategies, security hardening, and database persistence.

**Q: How do I update the application?**  
A: Modify the manifests and run `kubectl apply -f ./release/kubernetes-manifests.yaml` again.

**Q: Why is the LoadBalancer taking so long?**  
A: Cloud providers typically take 2-5 minutes to provision LoadBalancers. Check with `kubectl get service frontend-external -w`.

**Q: How do I connect to a different cluster?**  
A: Use `kubectl config use-context <context-name>` or set `KUBECONFIG` environment variable to your cluster config file.

---

This is not an official Google project.
