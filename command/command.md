# おうちでK8s -入門編-

## 1. はじめに

### 1.3. 準備するもの

#### 1.3.4. Dockerのインストール

```sh
$ sudo apt-get update
$ sudo apt-get install ca-certificates curl
$ sudo install -m 0755 -d /etc/apt/keyrings
$ sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc
$ sudo chmod a+r /etc/apt/keyrings/docker.asc
$ echo \
    "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.asc] https://download.docker.com/linux/ubuntu \
    $(. /etc/os-release && echo "${UBUNTU_CODENAME:-$VERSION_CODENAME}") stable" | \
    sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
$ sudo apt-get update
$ sudo apt-get install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
```

```sh
$ sudo docker run hello-world
```

```sh
$ sudo groupadd docker
$ sudo usermod -aG docker $USER
```

#### 1.3.5. Kubernetes(minikube)のインストール

```sh
$ curl -LO https://github.com/kubernetes/minikube/releases/latest/download/minikube-linux-amd64
$ sudo install minikube-linux-amd64 /usr/local/bin/minikube && rm minikube-linux-amd64
```

#### 1.3.6. minikubeの起動

```sh
$ minikube start
```

#### 1.3.7. kubectlのインストール

```sh
$ curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl"
$ sudo install -o root -g root -m 0755 kubectl /usr/local/bin/kubectl
```

```sh
$ kubectl version
```

## 2. アプリケーションとコンテナイメージの構築

### 2.1. コンテナで動作させるアプリケーションの準備

```sh
$ curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.40.3/install.sh | bash
$ \. "$HOME/.nvm/nvm.sh"
$ nvm install 22
$ node -v
$ npm -v
```

```sh
$ npx create-next-app@latest sample-app --yes
$ cd sample-app
$ npm run dev
```

### 2.2. コンテナイメージの作成

```sh
$ docker buildx build -t sample-app:first-build .
```

### 2.3. コンテナの実行

```sh
$ docker run -p 3000:3000 sample-app:first-build
```

```sh
$ curl http://localhost:3000/health
```

```sh
$ docker ps
```

```sh
$ docker stop <CONTAINER-ID>
```

### 2.4. イメージの保存

```sh
$ export GHCR_PAT=<取得したトークン>
$ echo $GHCR_PAT | docker login ghcr.io -u <GITHUB_USERNAME> --password-stdin
```

```sh
$ docker tag sample-app:first-build ghcr.io/<GITHUB_USERNAME>/sample-app:v1
$ docker push ghcr.io/<GITHUB_USERNAME>/sample-app:v1
```

## 3. Kubernetesへのデプロイ

### 3.1. podの設計と実行

```sh
$ kubectl apply -f sample-app-replica-set.yml
```

```sh
$ kubectl get pods
```

```sh
$ kubectl delete pod <POD-NAME>
$ kubectl get pods
```

### 3.2. 負荷分散

```sh
$ kubectl apply –f sample-app-service.yml
```

```sh
$ minikube service sample-app-service --url
```

```sh
$ curl http://<SAMPLE-APP-SERVICE-IP>:30000/health #A
```

### 3.3. ヘルスチェック

```sh
$ kubectl apply -f sample-app-replica-set.yml
```

### 3.4. 新しいバージョンのデプロイ

#### 3.4.1. デプロイ

```sh
$ kubectl delete replicaset sample-app
```

```sh
$ kubectl apply -f sample-app-deployment.yml
$ kubectl get pods
```

#### 3.4.2. カナリアリリース

```sh
$ docker buildx build -t ghcr.io/<GITHUB_USERNAME>/sample-app:v2 .
$ docker push ghcr.io/<GITHUB_USERNAME>/sample-app:v2
```

```sh
$ kubectl apply -f sample-app-canary-deployment.yml
```

```sh
$ minikube dashboard
```

```sh
$ kubectl apply -f sample-app-deployment.yml
```

```sh
$ kubectl describe deployment/sample-app
```

### 3.5. ロールバック  

```sh
$ kubectl rollout history deployment/sample-app
```

```sh
$ kubectl rollout undo deployment/sample-app --to-revision=1
```

```sh
$ kubectl describe deployment/sample-app
```

### 3.6. 複数サービスの接続  

```sh
$ kubectl run -i --tty lookup --image=busybox /bin/sh
```

```sh
/ # nslookup sample-app-service.default.svc.cluster.local
```

```sh
$ kubectl get services
```
