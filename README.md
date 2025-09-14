# Kubernetes on GCP with Spring Boot — Hands-on Labs

This repo contains everything I built while completing **“Kubernetes for Beginners: Google Cloud, AWS & Azure (2020)”** on Udemy.  
The projects walk from a single REST API → web apps → MySQL + Config/Secrets → microservices with Ingress → autoscaling → Istio → Helm.

---

## Table of Contents

- [Tech & Prereqs](#tech--prereqs)
- [Folder Map](#folder-map)
- [Quick Start on GKE](#quick-start-on-gke)
- [01 — Hello World REST API](#01--hello-world-rest-api)
- [02 — Todo Web App (H2)](#02--todo-web-app-h2)
- [03 — Todo Web App (MySQL, Compose → K8s, ConfigMaps, Secrets, PV/PVC)](#03--todo-web-app-mysql-compose--k8s-configmaps-secrets-pvpvc)
- [04/05 — Currency Exchange & Conversion (Ingress)](#0405--currency-exchange--conversion-ingress)
- [06 — “Cloud” extras (RBAC, Ingress) + HPA Autoscaling](#06--cloud-extras-rbac-ingress--hpa-autoscaling)
- [07–09 — Istio (Gateways, VirtualServices, Canary/Mirroring)](#0709--istio-gateways-virtualservices-canarymirroring)
- [10 — Helm (Charts & Releases)](#10--helm-charts--releases)
- [Tips, Cleanups & Notes](#tips-cleanups--notes)

---

## Tech & Prereqs

- **Java 8**, **Maven**
- **Docker Desktop**
- **Git**
- **gcloud** SDK and **kubectl**
- **GKE** Standard cluster (I created clusters manually from the GCP Console; commands are included as alternatives)
- (Optional later) **Kompose** (compose → k8s), **Helm** (v2 in my labs; v3 notes included)

Login to Docker Hub before pushes:

```bash
docker login
```

---

## Folder Map

- `01-hello-world-rest-api` — simple REST (hello endpoints), dockerized, deployed to GKE.
- `02-todo-web-application-h2` — Spring MVC + H2 (in-memory).
- `03-todo-web-application-mysql` — Spring MVC + MySQL (Docker, docker-compose → Kompose), ConfigMaps, Secrets, PV/PVC, Service.
- `04-currency-exchange-microservice-basic` — Microservice #1 + K8s manifests (incl. sample HPA yaml).
- `05-currency-conversion-microservice-basic` — Microservice #2 + Ingress (`ingress.yaml`) to share 1 LoadBalancer IP.
- `06-currency-conversion-microservice-cloud` — “Cloud” extras (RBAC, Ingress) and autoscaling demos.
- `07-currency-exchange-microservice-istio` — Service with Istio sidecars.
- `08-currency-conversion-microservice-istio` — Second service with Istio sidecars.
- `09-istio-scripts-and-configuration` — Gateways, VirtualServices, DestinationRules, mirroring/canary examples.
- `10-helm` — Helm chart for currency-exchange + script to set up Helm/Tiller (as used in the course).

---

## Quick Start on GKE

Create/connect to a cluster (either Console or CLI).

**Console (what I used first):**
- Create a cluster from **Kubernetes Engine** → **Clusters**.
- Open **Cloud Shell** (top right).

**CLI alternative:**
```bash
# create cluster (example; adjust region, version, size)
gcloud container clusters create gke-labs   --zone us-central1-a --num-nodes=2

# get kubeconfig locally
gcloud container clusters get-credentials gke-labs --zone us-central1-a
```

First smoke-test deployment in Cloud Shell (what I did before touching Eclipse):

```bash
kubectl create deployment hello-world-rest-api   --image=in28min/hello-world-rest-api:0.0.1.RELEASE

kubectl expose deployment hello-world-rest-api   --type=LoadBalancer --port=8080

kubectl get svc
# Open EXTERNAL-IP:8080/hello-world
```

---

## 01 — Hello World REST API

**Run locally (Eclipse):**
- Run `RestfulWebServicesApplication.java` as Java Application.
- Check `http://localhost:8080/hello-world`

**Build & push image (I parameterized the Docker repo in `pom.xml`):**
- In `pom.xml`, set:
  ```xml
  <repository>ravisoni123/${project.name}</repository>
  ```
- From project root:
  ```bash
  mvn clean install
  # or build with Docker directly (equivalent):
  # docker build -t ravisoni123/hello-world-rest-api:0.0.4-SNAPSHOT .
  docker push ravisoni123/hello-world-rest-api:0.0.4-SNAPSHOT
  ```

**Roll the image on GKE (connected to the cluster):**
```bash
kubectl set image deployment/hello-world-rest-api   hello-world-rest-api=ravisoni123/hello-world-rest-api:0.0.4-SNAPSHOT

kubectl get pods
kubectl get svc
# Hit: http://<LB-EXTERNAL-IP>:8080/hello-world
```

**Generate manifests from the live objects (for reference):**
```bash
kubectl get deployment hello-world-rest-api -o yaml > deployment.yaml
kubectl get service    hello-world-rest-api -o yaml > service.yaml
```

---

## 02 — Todo Web App (H2)

- Run locally with `com.in28minutes.springboot.web.SpringBootFirstWebApplication`
- Login: **`in28minutes` / `dummy`**
- Containerize & push (same pattern as #01), then deploy with your deployment/service YAMLs or `kubectl create deployment …` + `kubectl expose …`.

---

## 03 — Todo Web App (MySQL, Compose → K8s, ConfigMaps, Secrets, PV/PVC)

**Local MySQL (for testing):**
```bash
docker run --detach   --env MYSQL_ROOT_PASSWORD=dummypassword   --env MYSQL_USER=todos-user   --env MYSQL_PASSWORD=dummytodos   --env MYSQL_DATABASE=todos   --name mysql   --publish 3306:3306 mysql:5.7
```

Connect & verify:
```bash
# using mysqlsh or mysql client
mysql -u todos-user -p -h 127.0.0.1 -P 3306
-- password: dummytodos
USE todos;
SELECT * FROM todo; -- app creates table on first run
```

**Compose (app + DB) and convert to K8s:**
```bash
# run locally if you want
docker-compose up -d

# convert to k8s
kompose convert -f docker-compose.yml -o k8s/
kubectl apply -f k8s/
```

**Use ConfigMaps & Secrets instead of hard-coding in YAML:**
```bash
kubectl create configmap mysql-config   --from-literal=MYSQL_DATABASE=todos

kubectl create secret generic mysql-secrets   --from-literal=MYSQL_ROOT_PASSWORD=dummypassword   --from-literal=MYSQL_PASSWORD=dummytodos
```
Reference these in your Deployment/StatefulSet env vars.  
Add **PersistentVolumeClaim** for MySQL data and a **ClusterIP** Service for the DB.

---

## 04/05 — Currency Exchange & Conversion (Ingress)

**Build & push both services:**
```bash
# from each folder
mvn clean install
docker push <your-dockerhub>/<service>:<tag>
```

**Deploy to GKE with the provided YAMLs** (`deployment.yaml` in each module).  
Test endpoints:

- Exchange (sample):
  ```
  http://<IP>:8000/currency-exchange/from/USD/to/INR
  ```
- Conversion (sample):
  ```
  http://<IP>:8100/currency-conversion/from/AUD/to/INR/quantity/10
  ```

**Ingress (shared public IP):**  
Apply `05-currency-conversion-microservice-basic/ingress.yaml` to route both services through one LoadBalancer:
```bash
kubectl apply -f 05-currency-conversion-microservice-basic/ingress.yaml
# Then use:
# http://<INGRESS-IP>/currency-exchange/from/USD/to/INR
# http://<INGRESS-IP>/currency-conversion/from/AUD/to/INR/quantity/10
```

---

## 06 — “Cloud” extras (RBAC, Ingress) + HPA Autoscaling

This module contains additional manifests such as **RBAC** (`02-rbac.yml`) and another Ingress example (`01-ingress.yaml`).

**Horizontal Pod Autoscaler** (demo):
```bash
# quick command form
kubectl autoscale deployment currency-exchange   --min=1 --max=3 --cpu-percent=10
```

---

## 07–09 — Istio (Gateways, VirtualServices, Canary/Mirroring)

- `09-istio-scripts-and-configuration/` contains:
  - `01-helloworld-deployment.yaml`
  - `02-creating-http-gateway.yaml`
  - `03-creating-virtualservice-external.yaml`
  - `04-helloworld-multiple-deployments.yaml`
  - `05-helloworld-mirroring.yaml`
  - `06-helloworld-canary.yaml`
  - …and a README with setup commands.

**Typical flow:**
```bash
# label ns to inject sidecars
kubectl label namespace default istio-injection=enabled

# deploy app + create Gateway/VirtualService
kubectl apply -f 09-istio-scripts-and-configuration/01-helloworld-deployment.yaml
kubectl apply -f 09-istio-scripts-and-configuration/02-creating-http-gateway.yaml
kubectl apply -f 09-istio-scripts-and-configuration/03-creating-virtualservice-external.yaml
```

The `07-...-istio` and `08-...-istio` folders are the two services rebuilt/rerun with sidecars.

---

## 10 — Helm (Charts & Releases)

```bash
# in Cloud Shell after uploading helm-tiller.sh
chmod +x 10-helm/helm-tiller.sh
./10-helm/helm-tiller.sh
```

**Install the currency-exchange chart:**
```bash
helm install ./currency-exchange --name=currency-services
kubectl get all
```

To create **currency-conversion** via Helm, duplicate the chart folder, update the image in `values.yaml`, then:

```bash
helm install ./currency-conversion --name=currency-services-1
kubectl get svc
```

---

## Tips, Cleanups & Notes

- **Image naming**: I used Docker Hub repo `ravisoni123/${project.name}` set inside each `pom.xml`.
- **Secrets**: Don’t commit real credentials.
- **Ingress**: GKE will provision a Google Cloud HTTP(S) Load Balancer. Check status with `kubectl describe ingress`.
- **Delete cluster** to avoid costs:
  ```bash
  gcloud container clusters delete gke-labs --zone us-central1-a
  ```

---