# Devops-Project-3-Kubernetes-Cluster-Management
# 🐳 Kubernetes Deployment with Prometheus & Grafana Monitoring on EKS

This project demonstrates deploying a containerized Apache-PHP web application on **Amazon EKS**, and monitoring it using **Prometheus** and **Grafana** via Helm. It also features **Horizontal Pod Autoscaling (HPA)** based on CPU usage.

---

## 📦 Project Structure

```
.
├── deployment.yaml         # Deployment manifest for Apache-PHP web server
└── README.md                      # Project documentation
```

---

## 🚀 What I Did

### ✅ 1. Deployed a Web Application on EKS

Created the deployment YAML:
```bash
kubectl create deployment mywebd --image=vimal13/apache-webserver-php --dry-run=client -o yaml > deployment.yaml
```

Applied it to the EKS cluster:
```bash
kubectl apply -f deployment.yaml
```

---

### 🌐 2. Exposed the App via LoadBalancer

```bash
kubectl expose deployment mywebd --type=LoadBalancer --port=80
```

---

### 📊 3. Installed Prometheus & Grafana Using Helm

Add the Helm chart repo:
```bash
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm repo update
```

Install the monitoring stack:
```bash
helm install monitoring prometheus-community/kube-prometheus-stack --namespace monitoring --create-namespace
helm list -n monitoring

```

---

### 🔒 4. Accessed Grafana Dashboard

Edit Grafana service to LoadBalancer:
```bash
kubectl edit svc monitoring-grafana -n monitoring
```

Get the external IP:
```bash
kubectl get svc -n monitoring
kubectl port-forward svc/monitoring-grafana -n monitoring 3000:80

```

Grafana default credentials:
- **Username:** `admin`
- **Password:** `prom-operator` *(can vary, verify with:)*
```bash
kubectl get secret monitoring-grafana -n monitoring -o jsonpath="{.data.admin-password}" | base64 --decode
```

---

### ⚙️ 5. Configured Horizontal Pod Autoscaler (HPA)

Enabled autoscaling based on 50% CPU:
```bash
kubectl autoscale deployment mywebd --cpu-percent=50 --min=1 --max=10
```

Simulated traffic using BusyBox:
```bash
kubectl run -i --tty load-generator --image=busybox /bin/sh
while true; do wget -q -O- http://<EXTERNAL-IP>; done
```

---

### 📈 6. Observed Scaling and Metrics in Grafana

Check HPA status:
```bash
kubectl get hpa
```

Watch pod scaling in real time depending on the load.

Imported dashboards in Grafana:
- **Kubernetes / Compute Resources / Cluster**
- **Node Exporter Full**
- **Prometheus Stats**

---

## 🌍 Live Monitoring

- **Application URL:** http://<LoadBalancer-IP>
- **Grafana URL:** http://<Grafana-LoadBalancer-IP>
- **Dashboards:** Kubernetes / Node Exporter / Prometheus Metrics

---

✅ *Successfully deployed and monitored a containerized app with full observability using Prometheus and Grafana on EKS!* 🚀
