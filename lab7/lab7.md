# Лабораторна робота №7 (РГР)

## Відомості

### Тема

Розгортання застосунку за допомогою Kubernetes

### Мета

Надбання практичних навичок роботи з Kubernetes

## Підготовка

### Встановлення Kubernetes

```bash
sudo apt-get update
sudo apt-get install -y apt-transport-https ca-certificates curl gnupg
curl -fsSL https://pkgs.k8s.io/core:/stable:/v1.29/deb/Release.key | sudo gpg --dearmor -o /etc/apt/keyrings/kubernetes-apt-keyring.gpg
sudo chmod 644 /etc/apt/keyrings/kubernetes-apt-keyring.gpg
echo 'deb [signed-by=/etc/apt/keyrings/kubernetes-apt-keyring.gpg] https://pkgs.k8s.io/core:/stable:/v1.29/deb/ /' | sudo tee /etc/apt/sources.list.d/kubernetes.list
sudo chmod 644 /etc/apt/sources.list.d/kubernetes.list
sudo apt-get update
sudo apt-get install -y kubectl
```

### Встановлення Minikube для Rancher

```bash
curl -LO https://storage.googleapis.com/minikube/releases/latest/minikube-linux-amd64
sudo install minikube-linux-amd64 /usr/local/bin/minikube
minikube start
```

#### Перевірка

```bash
$ kubectl get nodes
NAME       STATUS   ROLES           AGE     VERSION
minikube   Ready    control-plane   3h28m   v1.35.1
```

## Хід роботи

### Розгортання Redis

```bash
./deployment$ kubectl apply -f infrastructure/redis/redis.deployment.yaml
deployment.apps/redis created
./deployment$ kubectl apply -f infrastructure/redis/redis.svc.yaml
service/redis created
```

### Створення токена

![alt text](image-1.png)

### Авторизація kubernetes кластера

```bash
./deployment$ kubectl create secret docker-registry gitlab-registry-secret \
  --docker-server=registry.gitlab.com \
  --docker-username=TockePie \
  --docker-password=glpat-****** \
  --docker-email=mkradozhon@gmail.com \
  --namespace=default
secret/gitlab-registry-secret created
```

#### Перевірка

```bash
./deployment$ kubectl get pods
NAME                     READY   STATUS    RESTARTS   AGE
redis-69d8bfb686-bwrln   1/1     Running   0          17m
```

### Створення та запуск бекенду

- **Команди**

```bash
docker login registry.gitlab.com
docker build -t registry.gitlab.com/tockepie/hiveemulator/communication-control:latest -f ./src/CommunicationControl/DevOpsProject/Dockerfile .
docker push registry.gitlab.com/tockepie/hiveemulator/communication-control:latest
cd ~/Documents/studying/hiveemulator/deployment
kubectl apply -f app/communication-control/com-control.deployment.yaml
```

- **Процес**

```bash
/hiveemulator$ docker login registry.gitlab.com
Username: tockepie
Password:

WARNING! Your credentials are stored unencrypted in '/home/maxim/.docker/config.json'. Configure a credential helper to remove this warning. See https://docs.docker.com/go/credential-store/

Login Succeeded

/hiveemulator$ docker build -t registry.gitlab.com/tockepie/hiveemulator/communication-control:latest -f ./src/CommunicationControl/DevOpsProject/Dockerfile .
[+] Building 22.2s (9/9) FINISHED                                                                                 docker:default
 => [internal] load build definition from Dockerfile                                                                        0.0s
 => => transferring dockerfile: 362B                                                                                        0.0s
 => [internal] load metadata for mcr.microsoft.com/dotnet/aspnet:8.0                                                        1.2s
 => [internal] load .dockerignore                                                                                           0.0s
 => => transferring context: 2B                                                                                             0.0s
 => [1/4] FROM mcr.microsoft.com/dotnet/aspnet:8.0@sha256:d4d80bf500f4c8307e5c44bf61eb58aec027da07c4d1c40816846fe5eef3f34  14.2s
 => => resolve mcr.microsoft.com/dotnet/aspnet:8.0@sha256:d4d80bf500f4c8307e5c44bf61eb58aec027da07c4d1c40816846fe5eef3f34d  0.0s
 => => sha256:d0f61936dbf46d6ba1520a2e4e1ac4cca44617e66ba139f344831c046ee99512 1.58kB / 1.58kB                              0.0s
 => => sha256:554e179c96488d255b95238696fa14e23407c3dcd1acea4dd4dc3c8059d86dc7 2.52kB / 2.52kB                              0.0s
 => => sha256:4f218a7f69dc742a56d551bce7e022a96d279448a43b383b6a2dcae2e89485eb 3.29kB / 3.29kB                              1.1s
 => => sha256:d4d80bf500f4c8307e5c44bf61eb58aec027da07c4d1c40816846fe5eef3f34d 1.08kB / 1.08kB                              0.0s
 => => sha256:6db0909c4473287ed4d1f950d26b8bc5b7b4206d365a0e7740cb89e46979153e 28.24MB / 28.24MB                            5.8s
 => => sha256:8a4bd0e0a35d02b2c56f27f0fdd9a384dd93aa271f00f8ab007a85ab7911ea78 18.74MB / 18.74MB                           10.0s
 => => sha256:f08927b81ba5ccf716dd8b726a9e79e59f141af47aa0842cd0b637f1d21bc8a8 32.25MB / 32.25MB                           12.6s
 => => sha256:cc471c325bf87bbcee9dfcc97d067a9a09fbd4ecb15aef95ebc96bbcffced994 152B / 152B                                  6.0s
 => => extracting sha256:6db0909c4473287ed4d1f950d26b8bc5b7b4206d365a0e7740cb89e46979153e                                   4.2s
 => => sha256:3c6d3c066084b175dce93ba5776b5dd7f036edf2e404612d5fa93ccf116f0c27 11.09MB / 11.09MB                            8.3s
 => => extracting sha256:8a4bd0e0a35d02b2c56f27f0fdd9a384dd93aa271f00f8ab007a85ab7911ea78                                   1.4s
 => => extracting sha256:4f218a7f69dc742a56d551bce7e022a96d279448a43b383b6a2dcae2e89485eb                                   0.0s
 => => extracting sha256:f08927b81ba5ccf716dd8b726a9e79e59f141af47aa0842cd0b637f1d21bc8a8                                   1.0s
 => => extracting sha256:cc471c325bf87bbcee9dfcc97d067a9a09fbd4ecb15aef95ebc96bbcffced994                                   0.0s
 => => extracting sha256:3c6d3c066084b175dce93ba5776b5dd7f036edf2e404612d5fa93ccf116f0c27                                   0.3s
 => [internal] load build context                                                                                           0.0s
 => => transferring context: 4.18kB                                                                                         0.0s
 => [2/4] WORKDIR /app                                                                                                      4.1s
 => [3/4] RUN groupadd --gid 1000 appuser &&     useradd --uid 1000 --gid appuser --shell /bin/bash --create-home appuser   2.2s
 => [4/4] COPY --chown=appuser:appuser published/ ./                                                                        0.2s
 => exporting to image                                                                                                      0.1s
 => => exporting layers                                                                                                     0.1s
 => => writing image sha256:c77c10965460b3b12892a912b05f8dfb975884fefa1a78a2ec556dfdaf785dc8                                0.0s
 => => naming to registry.gitlab.com/tockepie/hiveemulator/communication-control:latest

/hiveemulator$ docker push registry.gitlab.com/tockepie/hiveemulator/communication-control:latest
The push refers to repository [registry.gitlab.com/tockepie/hiveemulator/communication-control]
df1d98911b12: Pushed
27b7871cc2b9: Pushed
d3f1697e6d83: Pushed
5595a2e3b311: Pushed
758b4d31f77e: Pushed
9189d91b51c7: Pushed
2ec4e7571de3: Pushed
aa15fc47c63e: Pushed
6143ee9e3de0: Pushed
latest: digest: sha256:6ed7ed4870f0650aaae5cd72a889702d1110f7ee89dfeaa5272ede7bb647fc3d size: 2205

/hiveemulator$ cd ~/Documents/studying/hiveemulator/deployment

/deployment$ kubectl apply -f app/communication-control/com-control.deployment.yaml
deployment.apps/com-control configured
```

### Підготовка та запуск фронтенду

- **Команди**

```bash
docker build -t registry.gitlab.com/tockepie/hiveemulator/map-client:latest .
docker push registry.gitlab.com/tockepie/hiveemulator/map-client:latest
kubectl apply -f app/map-client/map-client.config.yaml
kubectl apply -f app/map-client/map-client.deployment.yaml
kubectl apply -f app/map-client/map-client.svc.yaml
```

- **Процес**

```bash
/src/MapClient$ docker build -t registry.gitlab.com/tockepie/hiveemulator/map-client:latest .
[+] Building 0.9s (7/7) FINISHED                                                                                  docker:default
 => [internal] load build definition from Dockerfile                                                                        0.0s
 => => transferring dockerfile: 185B                                                                                        0.0s
 => [internal] load metadata for docker.io/library/nginx:alpine                                                             0.6s
 => [internal] load .dockerignore                                                                                           0.0s
 => => transferring context: 2B                                                                                             0.0s
 => CACHED [1/2] FROM docker.io/library/nginx:alpine@sha256:f46cb72c7df02710e693e863a983ac42f6a9579058a59a35f1ae36c9958e4c  0.0s
 => [internal] load build context                                                                                           0.0s
 => => transferring context: 628.70kB                                                                                       0.0s
 => [2/2] COPY ./dist /usr/share/nginx/html                                                                                 0.1s
 => exporting to image                                                                                                      0.1s
 => => exporting layers                                                                                                     0.0s
 => => writing image sha256:54fdb0c3ec32ebc507e5d34375b3318fef2b13b08e1f6ddc30b957d6e56ff740                                0.0s
 => => naming to registry.gitlab.com/tockepie/hiveemulator/map-client:latest

/src/MapClient$ docker push registry.gitlab.com/tockepie/hiveemulator/map-client:latest
The push refers to repository [registry.gitlab.com/tockepie/hiveemulator/map-client]
69ec4e9dbf2e: Pushed
d408059e7553: Pushed
5693fac86db4: Pushed
04297a721e7f: Pushed
e0fe744d26d4: Pushed
09c3b60a3926: Pushed
ea6528e53783: Pushed
5bb518009c83: Pushed
989e799e6349: Pushed
latest: digest: sha256:da91ce27fc484fdd61ebd633e86857f4c45c041cfd2365e2f7fd88d39ee07b01 size: 2199

/src/MapClient$ kubectl apply -f app/map-client/map-client.config.yaml
configmap/map-client-config created

/src/MapClient$ kubectl apply -f app/map-client/map-client.deployment.yaml
deployment.apps/map-client created

/src/MapClient$ kubectl apply -f app/map-client/map-client.svc.yaml
service/map-client created

```

### Перевірка подів і сервісів

```bash
$ kubectl get pods
NAME                           READY   STATUS    RESTARTS   AGE
com-control-548cbd4869-g5n6v   1/1     Running   0          10m
map-client-5dffc45bd6-ffpds    1/1     Running   0          97s
redis-69d8bfb686-bwrln         1/1     Running   0          51m
$ kubectl get svc
NAME         TYPE        CLUSTER-IP      EXTERNAL-IP   PORT(S)    AGE
kubernetes   ClusterIP   10.96.0.1       <none>        443/TCP    4h16m
map-client   ClusterIP   10.105.234.48   <none>        80/TCP     2m27s
redis        ClusterIP   10.99.202.251   <none>        6379/TCP   52m

```

## Додаткове завдання

### ingress.yaml

```yml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: hive-ingress
spec:
  rules:
    - http:
        paths:
          - path: /control
            pathType: Prefix
            backend:
              service:
                name: com-control
                port:
                  number: 80
          - path: /
            pathType: Prefix
            backend:
              service:
                name: map-client
                port:
                  number: 80
```

### Процес

```bash
/deployment$ minikube addons enable ingress
💡  ingress is an addon maintained by Kubernetes. For any concerns contact minikube on GitHub.
You can view the list of minikube maintainers at: https://github.com/kubernetes/minikube/blob/master/OWNERS
    ▪ Using image registry.k8s.io/ingress-nginx/kube-webhook-certgen:v1.6.7
    ▪ Using image registry.k8s.io/ingress-nginx/controller:v1.14.3
    ▪ Using image registry.k8s.io/ingress-nginx/kube-webhook-certgen:v1.6.7
🔎  Verifying ingress addon...
🌟  The 'ingress' addon is enabled

/deployment$ nano ingress.yaml
/deployment$ kubectl apply -f ingress.yaml
ingress.networking.k8s.io/hive-ingress created
```

### Перевірка подів і сервісів

```bash
$ kubectl get pods,svc,ing
NAME                               READY   STATUS    RESTARTS   AGE
pod/com-control-548cbd4869-g5n6v   1/1     Running   0          17m
pod/map-client-5dffc45bd6-ffpds    1/1     Running   0          8m42s
pod/redis-69d8bfb686-bwrln         1/1     Running   0          58m

NAME                 TYPE        CLUSTER-IP      EXTERNAL-IP   PORT(S)    AGE
service/kubernetes   ClusterIP   10.96.0.1       <none>        443/TCP    4h22m
service/map-client   ClusterIP   10.105.234.48   <none>        80/TCP     8m33s
service/redis        ClusterIP   10.99.202.251   <none>        6379/TCP   58m

NAME                                     CLASS   HOSTS   ADDRESS        PORTS   AGE
ingress.networking.k8s.io/hive-ingress   nginx   *       192.168.49.2   80      2m34s

```

## Результат

![alt text](image-2.png)

## Порівняльний аналіз варіантів розгортання

| Характеристика   | Docker Compose                                          | Kubernetes (Minikube)                                                             |
| :--------------- | :------------------------------------------------------ | :-------------------------------------------------------------------------------- |
| **Оркестрація**  | Керує контейнерами на одному вузлі.                     | Керує кластером вузлів та автоматизує життєвий цикл подів.                        |
| **Відновлення**  | Потребує ручного втручання або простих restart-політик. | Функція **Self-healing**: автоматично перезапускає поди при збоях.                |
| **Конфігурація** | Змінні оточення часто жорстко прописані.                | Використання **ConfigMap** дозволяє змінювати налаштування без перезбірки образу. |
| **Мережа**       | Потребує ручного керування портами на хості.            | **Ingress Controller** забезпечує єдину точку входу та розумний роутинг трафіку.  |

**Висновок аналізу:** Kubernetes є більш гнучким інструментом для складних мікросервісних систем, оскільки забезпечує автоматичне масштабування та вищу відказостійкість порівняно з Docker Compose.

## Висновки

У ході виконання РГР було отримано практичний досвід розгортання та налаштування мікросервісної архітектури «hiveemulator» у середовищі **Kubernetes** за допомогою **Minikube**, що дозволило успішно реалізувати повний цикл DevOps: від збірки та завантаження образів до приватного реєстру **GitLab** до конфігурації складних механізмів маршрутизації через **Ingress Controller**. Застосування **ConfigMaps** для динамічного керування параметрами без перезбірки образів та налаштування **Services** для забезпечення стійкого зв’язку між компонентами (Redis, .NET backend, Frontend) наочно продемонструвало переваги оркестрації над традиційним Docker Compose, зокрема в питаннях самовідновлення (**Self-healing**), прозорого вирішення проблем **CORS** та гнучкості керування інфраструктурою як кодом.
