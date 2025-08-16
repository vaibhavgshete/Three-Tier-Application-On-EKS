# 🚀 Three-Tier Application Deployment on AWS EKS

This documentation explains how I deployed a **Three-Tier Application** (Frontend: ReactJS, Backend: Node.js, Database: MongoDB) on **Amazon EKS** using Docker, ECR, and ALB Ingress Controller.

---

## 📌 Architecture Overview

- **Frontend** → ReactJS  
- **Backend** → Node.js  
- **Database** → MongoDB  
- **Containerization** → Docker  
- **Image Registry** → AWS Elastic Container Registry (ECR)  
- **Orchestration** → Amazon EKS (2 worker nodes)  
- **Ingress** → AWS ALB Ingress Controller  
- **Domain** → `todo.vaibhavgshete.com`

---

## ⚙️ Steps to Deploy

### 1. 🐳 Containerization with Docker

- Created Dockerfiles for:
  
  - **Frontend (ReactJS)**
  - **Backend (Node.js)**

- Built images locally and tagged them:
  
  ```bash
  docker build -t <frontend-image> .
  docker build -t <backend-image> .
  ```

### 2. 📦 Push Images to AWS ECR

- Created ECR repositories for **frontend** and **backend**.

- Logged in to ECR:
  
  ```bash
  aws ecr get-login-password --region <region> | docker login --username AWS --password-stdin <account_id>.dkr.ecr.<region>.amazonaws.com
  ```

- Tag image
  
  ```bash
  docker tag three-tier-backend:latest <account_id>.dkr.ecr.us-east-1.amazonaws.com/three-tier-backend:latest
  ```

- Push docker image to ECR
  
  ```bash
  docker push <account_id>.dkr.ecr.us-east-1.amazonaws.com/three-tier-backend:latest
  ```

- Perform same steps for frontend docker image.

### 3. ☸️ Create EKS Cluster

- Used `eksctl` to create a cluster with **2 worker nodes**:
  
  ```bash
  eksctl create cluster --name three-tier-cluster --region us-east-1 --node-type t2.medium --nodes-min 2 --nodes-max 2
  ```

- Update kubeconfig to point to our cluster
  
  ```bash
  aws eks update-kubeconfig --region us-east-1 --name three-tier-cluster
  ```

- Create namespace called `three-tier`

### 4. 📜 Kubernetes Manifests

Created the following manifests:

#### a) **Frontend**

- **deployment.yaml**
  
  ```yaml
  apiVersion: apps/v1
  kind: Deployment
  metadata:
    name: frontend
    namespace: three-tier
    labels:
      role: frontend
      env: demo
  spec: 
    replicas: 1
    strategy:
      type: RollingUpdate
      rollingUpdate:
        maxSurge: 1
        maxUnavailable: 25%
    selector:
      matchLabels: 
        role: frontend
    template:
      metadata:
        labels:
          role: frontend
      spec: 
        imagePullSecrets:
        - name: ecr-registry-secret
        containers:
        - name: frontend
          image: 635218167984.dkr.ecr.us-east-1.amazonaws.com/three-tier-frontend:latest
          imagePullPolicy: Always
          env:
            - name: REACT_APP_BACKEND_URL
              value: "http://todo.vaibhavgshete.com/api/tasks"
          ports:
          - containerPort: 3000
  ```

- **service.yaml**
  
  ```yaml
  apiVersion: v1
  kind: Service
  metadata: 
    name: frontend
    namespace: three-tier
  spec:
    ports:
    - port: 3000
      protocol: TCP
    type: ClusterIP
    selector:
      role: frontend
  ```

#### b) **Backend**

- **deployment.yaml**
  
  ```yaml
  apiVersion: apps/v1
  kind: Deployment
  metadata: 
    name: api
    namespace: three-tier
    labels: 
      role: api
      env: demo
  spec: 
    replicas: 2
    strategy: 
      type: RollingUpdate
      rollingUpdate:
        maxSurge: 1
        maxUnavailable: 25%
    selector: 
      matchLabels:
        role: api
    template:
      metadata:
        labels:
          role: api
      spec:
        imagePullSecrets:
        - name: ecr-registry-secret
        containers:
        - name: api
          image: 635218167984.dkr.ecr.us-east-1.amazonaws.com/three-tier-backend:latest
          imagePullPolicy: Always
          env:
            - name: MONGO_CONN_STR
              value: mongodb://mongodb-svc:27017/todo?directConnection=true
            - name: MONGO_USERNAME
              valueFrom:
                secretKeyRef:
                  name: mongo-sec
                  key: username
            - name: MONGO_PASSWORD
              valueFrom:
                secretKeyRef:
                  name: mongo-sec
                  key: password
          ports:
          - containerPort: 8080
          livenessProbe: 
            httpGet:
              path: /ok
              port: 8080
            initialDelaySeconds: 2
            periodSeconds: 5
          readinessProbe:
            httpGet:
              path: /ok
              port: 8080
            initialDelaySeconds: 5
            periodSeconds: 5
            successThreshold: 1
  ```

- **service.yaml**
  
  ```yaml
  apiVersion: v1
  kind: Service
  metadata:
    name: api
    namespace: three-tier
  spec: 
    ports:
    - port: 8080
      protocol: TCP
    type: ClusterIP
    selector:
      role: api
  ```

#### c) **Database MongoDB**

- **deployment.yaml**
  
  ```yaml
  apiVersion: apps/v1
  kind: Deployment
  metadata: 
    namespace: three-tier
    name: mongodb
  spec: 
    replicas: 1
    selector:
      matchLabels:
        app: mongodb
    template:
      metadata:
        labels: 
          app: mongodb
      spec: 
        containers:
        - name: mon
          image: mongo:4.4.6
          command:
              - "numactl"
              - "--interleave=all"
              - "mongod"
              - "--wiredTigerCacheSizeGB"
              - "0.1"
              - "--bind_ip"
              - "0.0.0.0"
          ports:
          - containerPort: 27017
          resources:
            requests:
              memory: "512Mi"
              cpu: "250m"
            limits:
              memory: "1Gi"
              cpu: "500m"
          env: 
            - name: MONGO_INITDB_ROOT_USERNAME
              valueFrom:
                secretKeyRef:
                  name: mongo-sec
                  key: username
            - name: MONGO_INITDB_ROOT_PASSWORD
              valueFrom:
                secretKeyRef:
                  name: mongo-sec
                  key: password
          volumeMounts:
            - name: mongo-volume
              mountPath: /data/db
        volumes: 
        - name: mongo-volume
          persistentVolumeClaim:
            claimName: mongo-volume-claim
  ```

- service.yaml
  
  ```yaml
  apiVersion: v1
  kind: Service
  metadata:
    namespace: three-tier
    name: mongodb-svc
  spec:
    selector:
      app: mongodb
    ports:
    - name: mongodb-svc
      protocol: TCP
      port: 27017
      targetPort: 27017
  ```

- **secrets.yaml**
  
  ```yaml
  apiVersion: v1
  kind: Secret
  metadata: 
    namespace: three-tier
    name: mongo-sec
  type: Opaque
  data:  
    password: <encoded-password>
    username: <encoded-username>
  ```

#### d) **Ingress**

- **ingress.yaml**
  
  ```yaml
  apiVersion: networking.k8s.io/v1
  kind: Ingress
  metadata:
    name: mainlb
    namespace: three-tier
    annotations:
      alb.ingress.kubernetes.io/scheme: internet-facing
      alb.ingress.kubernetes.io/target-type: ip
      alb.ingress.kubernetes.io/listen-ports: '[{"HTTP": 80}]'
  spec:
    ingressClassName: alb
    rules:
      - host: todo.vaibhavgshete.com
        http:
          paths:
            - path: /api
              pathType: Prefix
              backend:
                service:
                  name: api
                  port:   
                    number: 3500
            - path: /
              pathType: Prefix
              backend:
                service:
                  name: frontend
                  port: 
                    number: 3000
  ```

- Command to deploy application on EKS Cluster
  
  ```bash
  kubectl apply -f <file-name.yaml>
  ```

---

### 5.🏗️ Create Policy and Role

- Download aws-load-balancer-controller policy: `curl -O https://raw.githubusercontent.com/kubernetes-sigs/aws-load-balancer-controller/v2.5.4/docs/install/iam_policy.json`

- Create policy on aws: `aws iam create-policy --policy-name AWSLoadBalancerControllerIAMPolicy --policy-document file://iam_policy.json`

- Allow to assume IAM role: `eksctl utils associate-iam-oidc-provider --region=us-east-2 --cluster=three-tier-cluster --approve`

- Create IAM Service Account which will assume IAM role to which we apply iam_policy: `eksctl create iamserviceaccount --cluster=three-tier-cluster --namespace=kube-system --name=aws-load-balancer-controller --role-name AmazonEKSLoadBalancerControllerRole --attach-policy-arn=arn:aws:iam::626072240565:policy/AWSLoadBalancerControllerIAMPolicy --approve --region=us-east-1`

---

### 6. 🏗️ Install AWS ALB Ingress Controller

- Installed ALB ingress controller: `helm install aws-load-balancer-controller eks/aws-load-balancer-controller -n kube-system --set clusterName=three-tier-cluster --set serviceAccount.create=false --set serviceAccount.name=aws-load-balancer-controller`

- Check if controller is successfully setup or not: `kubectl get deployment -n kube-system aws-load-balancer-controller`

- Check ingress deployment to verify alb endpoint: `kubectl get ingress -n three-tier`

---

### 7. 🌐 Domain Configuration

- Configured **CNAME record** in Route53:
  
  - **Host:** `todo`
  
  - **Value:** `<ALB-endpoint>`

- Verified application at:  
  👉 [http://todo.vaibhavgshete.com](http://todo.vaibhavgshete.com)

## Snapshots

- Create EKS Cluster
  ![Create EKS Cluster](./Screenshots/create-eks-cluster.png)

- EKS Cluster
  ![EKS Cluster](./Screenshots/eks-cluster.png)

- EKS Worker Nodes
  ![Worker Nodes](./Screenshots/eks-2-nodes.png)

- EKS App Verification
  ![EKS App Verification](./Screenshots/pods-deployment-service-and-ingress.png)

- Successful Deployment
  ![Successful Deployment](./Screenshots/Successful-deployment.png)
