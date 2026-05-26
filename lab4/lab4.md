# Лабораторна робота №4

## Відомості

### Тема

Розгортання застосунку за допомогою docker-compose

### Мета

Навчитися розгортати застосунок за допомогою контеріанізації і docker-compose на віртуальному сервері

## Хід роботи

### Налаштування акаунту

```bash
$ docker login
...
Login Succeeded
```

### Збірка backend

- **Команди**

```bash
dotnet publish ./src/CommunicationControl/DevOpsProject/DevOpsProject.CommunicationControl.API.csproj -c Release -o ./published

docker build -t mkrad/hive-backend -f ./src/CommunicationControl/DevOpsProject/Dockerfile .
```

- **Процес**

```bash
client$ dotnet publish ./src/CommunicationControl/DevOpsProject/DevOpsProject.CommunicationControl.API.csproj -c Release -o ./published
  Determining projects to restore...
  All projects are up-to-date for restore.
  DevOpsProject.Shared -> /home/maxim/Documents/studying/hiveemulator/src/CommunicationControl/DevOpsProject.Shared/bin/Release/net8.0/DevOpsProject.Shared.dll
/home/maxim/Documents/studying/hiveemulator/src/CommunicationControl/DevOpsProject.CommunicationControl.Logic/Services/RedisPublishService.cs(27,43): warning CS0618: 'RedisChannel.implicit operator RedisChannel(string)' is obsolete: 'It is preferable to explicitly specify a PatternMode, or use the Literal/Pattern methods' [/home/maxim/Documents/studying/hiveemulator/src/CommunicationControl/DevOpsProject.CommunicationControl.Logic/DevOpsProject.CommunicationControl.Logic.csproj]
  DevOpsProject.CommunicationControl.Logic -> /home/maxim/Documents/studying/hiveemulator/src/CommunicationControl/DevOpsProject.CommunicationControl.Logic/bin/Release/net8.0/DevOpsProject.CommunicationControl.Logic.dll
  DevOpsProject.CommunicationControl.API -> /home/maxim/Documents/studying/hiveemulator/src/CommunicationControl/DevOpsProject/bin/Release/net8.0/DevOpsProject.CommunicationControl.API.dll
  DevOpsProject.CommunicationControl.API -> /home/maxim/Documents/studying/hiveemulator/published/
client$ docker build -t mkrad/hive-backend -f ./src/CommunicationControl/DevOpsProject/Dockerfile .
[+] Building 31.1s (9/9) FINISHED                                                                                 docker:default
 => [internal] load build definition from Dockerfile                                                                        0.0s
 => => transferring dockerfile: 362B                                                                                        0.0s
 => [internal] load metadata for mcr.microsoft.com/dotnet/aspnet:8.0                                                        0.5s
 => [internal] load .dockerignore                                                                                           0.0s
 => => transferring context: 2B                                                                                             0.0s
 => [1/4] FROM mcr.microsoft.com/dotnet/aspnet:8.0@sha256:c5674b4fea451913485b342435baaf560ff8b24175667093b735aa8dc12afee  28.7s
 => => resolve mcr.microsoft.com/dotnet/aspnet:8.0@sha256:c5674b4fea451913485b342435baaf560ff8b24175667093b735aa8dc12afeec  0.0s
 => => sha256:c5674b4fea451913485b342435baaf560ff8b24175667093b735aa8dc12afeec 1.08kB / 1.08kB                              0.0s
 => => sha256:3db31eafe418eec02d19af3908302cf104ce3537dcdf909c966a6ed74d893ab5 32.25MB / 32.25MB                           27.0s
 => => sha256:12fe0c7867ca90e284557b7bdf3a056384beb79f92e50b0f4ab777662976e742 1.58kB / 1.58kB                              0.0s
 => => sha256:27d181c757ee932eb7aeba72ed8927f740d2b201cc09eb058ac893e8964cf40e 2.53kB / 2.53kB                              0.0s
 => => sha256:9f973913148e049cb89badeaa2bce2b9b0d84aac47aea5aa7c658203d8a5d02b 18.74MB / 18.74MB                           23.2s
 => => sha256:50f1e637c7f67fecc09e8cbbb6d7facd63c240bb4241da004b5187913b67193e 3.28kB / 3.28kB                              0.6s
 => => sha256:6815afd868dac2898d2dc1b452055c1501b69876a19ee234e55e6b1ad1b364dc 155B / 155B                                  0.8s
 => => sha256:5b1698eac8165367013bbefd9f51ae2fa9c45736f5ec7116a88baadbd90169b1 11.09MB / 11.09MB                           18.9s
 => => extracting sha256:9f973913148e049cb89badeaa2bce2b9b0d84aac47aea5aa7c658203d8a5d02b                                   0.5s
 => => extracting sha256:50f1e637c7f67fecc09e8cbbb6d7facd63c240bb4241da004b5187913b67193e                                   0.0s
 => => extracting sha256:3db31eafe418eec02d19af3908302cf104ce3537dcdf909c966a6ed74d893ab5                                   0.7s
 => => extracting sha256:6815afd868dac2898d2dc1b452055c1501b69876a19ee234e55e6b1ad1b364dc                                   0.0s
 => => extracting sha256:5b1698eac8165367013bbefd9f51ae2fa9c45736f5ec7116a88baadbd90169b1                                   0.3s
 => [internal] load build context                                                                                           0.2s
 => => transferring context: 6.98MB                                                                                         0.2s
 => [2/4] WORKDIR /app                                                                                                      0.7s
 => [3/4] RUN groupadd --gid 1000 appuser &&     useradd --uid 1000 --gid appuser --shell /bin/bash --create-home appuser   0.8s
 => [4/4] COPY --chown=appuser:appuser published/ ./                                                                        0.2s
 => exporting to image                                                                                                      0.1s
 => => exporting layers                                                                                                     0.1s
 => => writing image sha256:034ad5177dc85a22f5c01751400cbdfd9dbd2e30232f6ad20f743e2ce61d6ded                                0.0s
 => => naming to docker.io/mkrad/hive-backend
```

### Збірка frontend

- **Команди**

```bash
cd src/MapClient
docker build -t mkrad/hive-frontend .
cd ../..

dotnet publish ./src/CommunicationControl/DevOpsProject/DevOpsProject.CommunicationControl.API.csproj -c Release -o ./published

docker build -t mkrad/hive-backend -f ./src/CommunicationControl/DevOpsProject/Dockerfile .
```

- **Процес**

```bash
client$ cd src/MapClient
docker build -t mkrad/hive-frontend .
cd ../..
[+] Building 11.9s (7/7) FINISHED                                                                                 docker:default
 => [internal] load build definition from Dockerfile                                                                        0.0s
 => => transferring dockerfile: 185B                                                                                        0.0s
 => [internal] load metadata for docker.io/library/nginx:alpine                                                             0.6s
 => [internal] load .dockerignore                                                                                           0.0s
 => => transferring context: 2B                                                                                             0.0s
 => [internal] load build context                                                                                           0.0s
 => => transferring context: 628.69kB                                                                                       0.0s
 => [1/2] FROM docker.io/library/nginx:alpine@sha256:f46cb72c7df02710e693e863a983ac42f6a9579058a59a35f1ae36c9958e4ce0      10.8s
 => => resolve docker.io/library/nginx:alpine@sha256:f46cb72c7df02710e693e863a983ac42f6a9579058a59a35f1ae36c9958e4ce0       0.0s
 => => sha256:f46cb72c7df02710e693e863a983ac42f6a9579058a59a35f1ae36c9958e4ce0 10.33kB / 10.33kB                            0.0s
 => => sha256:08fe94b0d1e72fc687840f5696f6e107a85c327b1bcb8a7acc22f8c100227c67 2.50kB / 2.50kB                              0.0s
 => => sha256:e19aff8f2cce9241a3cbb1f501d16d9d76b7f22e7b544f4e373d8b22496bfcaf 952B / 952B                                  1.0s
 => => sha256:d0c7807749103be4b1fcd09378f16ed4146c79e76e97ad26d0545004cc67474c 12.32kB / 12.32kB                            0.0s
 => => sha256:d2a46166eee6d30856269bbf4ad826481d04dd4108aca73e3e974fab7fdb6dad 1.87MB / 1.87MB                              1.2s
 => => sha256:593488f95c358628770935110ccf26bd7b3aba382b10126980e630a6dd2757fc 626B / 626B                                  0.7s
 => => sha256:1549d7aec9620db68aa7a5ea05aa08590d8f46598bb4b4e0e356753b44c694d4 403B / 403B                                  1.2s
 => => sha256:1f25242adbdb4bf04c16ac9fbe5385a46cf0f1fbee7d8e7945ef342b794d1bf1 1.21kB / 1.21kB                              1.4s
 => => extracting sha256:d2a46166eee6d30856269bbf4ad826481d04dd4108aca73e3e974fab7fdb6dad                                   0.1s
 => => sha256:c32126d2b96c212b17a4fa8384c2aaf3e3418d4b2988c303df255de884a2a73a 1.40kB / 1.40kB                              1.6s
 => => sha256:c24026275c332ec39b54c7094c7ce6d97b0dde17bb91e53b4b2d7dd88da7d8f0 20.25MB / 20.25MB                            9.8s
 => => extracting sha256:593488f95c358628770935110ccf26bd7b3aba382b10126980e630a6dd2757fc                                   0.0s
 => => extracting sha256:e19aff8f2cce9241a3cbb1f501d16d9d76b7f22e7b544f4e373d8b22496bfcaf                                   0.0s
 => => extracting sha256:1549d7aec9620db68aa7a5ea05aa08590d8f46598bb4b4e0e356753b44c694d4                                   0.0s
 => => extracting sha256:1f25242adbdb4bf04c16ac9fbe5385a46cf0f1fbee7d8e7945ef342b794d1bf1                                   0.0s
 => => extracting sha256:c32126d2b96c212b17a4fa8384c2aaf3e3418d4b2988c303df255de884a2a73a                                   0.0s
 => => extracting sha256:c24026275c332ec39b54c7094c7ce6d97b0dde17bb91e53b4b2d7dd88da7d8f0                                   0.6s
 => [2/2] COPY ./dist /usr/share/nginx/html                                                                                 0.3s
 => exporting to image                                                                                                      0.1s
 => => exporting layers                                                                                                     0.1s
 => => writing image sha256:cd324e3951366f738b1314bfa1f02c67a7546cc79048531e36b3e9b9e495ab5d                                0.0s
 => => naming to docker.io/mkrad/hive-frontend                                                                              0.0s
client$ dotnet publish ./src/CommunicationControl/DevOpsProject/DevOpsProject.CommunicationControl.API.csproj -c Release -o ./published
  Determining projects to restore...
  All projects are up-to-date for restore.
  DevOpsProject.Shared -> /home/maxim/Documents/studying/hiveemulator/src/CommunicationControl/DevOpsProject.Shared/bin/Release/net8.0/DevOpsProject.Shared.dll
  DevOpsProject.CommunicationControl.Logic -> /home/maxim/Documents/studying/hiveemulator/src/CommunicationControl/DevOpsProject.CommunicationControl.Logic/bin/Release/net8.0/DevOpsProject.CommunicationControl.Logic.dll
  DevOpsProject.CommunicationControl.API -> /home/maxim/Documents/studying/hiveemulator/src/CommunicationControl/DevOpsProject/bin/Release/net8.0/DevOpsProject.CommunicationControl.API.dll
  DevOpsProject.CommunicationControl.API -> /home/maxim/Documents/studying/hiveemulator/published/
client$ docker build -t mkrad/hive-backend -f ./src/CommunicationControl/DevOpsProject/Dockerfile .
[+] Building 0.7s (9/9) FINISHED                                                                                  docker:default
 => [internal] load build definition from Dockerfile                                                                        0.0s
 => => transferring dockerfile: 362B                                                                                        0.0s
 => [internal] load metadata for mcr.microsoft.com/dotnet/aspnet:8.0                                                        0.5s
 => [internal] load .dockerignore                                                                                           0.0s
 => => transferring context: 2B                                                                                             0.0s
 => [internal] load build context                                                                                           0.1s
 => => transferring context: 6.98MB                                                                                         0.1s
 => [1/4] FROM mcr.microsoft.com/dotnet/aspnet:8.0@sha256:c5674b4fea451913485b342435baaf560ff8b24175667093b735aa8dc12afeec  0.0s
 => CACHED [2/4] WORKDIR /app                                                                                               0.0s
 => CACHED [3/4] RUN groupadd --gid 1000 appuser &&     useradd --uid 1000 --gid appuser --shell /bin/bash --create-home a  0.0s
 => CACHED [4/4] COPY --chown=appuser:appuser published/ ./                                                                 0.0s
 => exporting to image                                                                                                      0.0s
 => => exporting layers                                                                                                     0.0s
 => => writing image sha256:034ad5177dc85a22f5c01751400cbdfd9dbd2e30232f6ad20f743e2ce61d6ded                                0.0s
 => => naming to docker.io/mkrad/hive-backend
```

### Відправка у реєстр

Я вирішив завантажити контейнери на власний сервер. Тому перед наступним кроком нам потрібно змінити URL у `./src/MapClient/public/config.json`, щоб наш застосунок працював коректно на сервері:

```json
{
  "API": "http://192.168.1.141:8085/api/v1/client"
}
```

- **Команди**

```bash
docker tag communication-control:latest 192.168.1.141:5000/communication-control:latest
docker push 192.168.1.141:5000/communication-control:latest

docker tag map-client:latest 192.168.1.141:5000/map-client:latest
docker push 192.168.1.141:5000/map-client:latest
```

- **Процес**

```bash
client$ docker tag communication-control:latest 192.168.1.141:5000/communication-control:latest
client$ docker push 192.168.1.141:5000/communication-control:latest
The push refers to repository [192.168.1.141:5000/communication-control]
e05b0aab9d77: Layer already exists
cd5f7a97d0d2: Layer already exists
dddfb8426205: Layer already exists
1ad9591c448f: Pushed
641f22d71eb6: Layer already exists
da8bf02767ed: Pushed
2030df3dcc42: Layer already exists
926805728fe8: Pushed
9eb9a78eeb10: Pushed
latest: digest: sha256:53f14325a9af85d9b84a748fdf3df82cad211ad5eb95f692c1003efc42a1193c size: 2205
client$ docker tag map-client:latest 192.168.1.141:5000/map-client:latest
client$ docker push 192.168.1.141:5000/map-client:latest
The push refers to repository [192.168.1.141:5000/map-client]
121d8a6c28c9: Pushed
da3ac26fdf0f: Pushed
7b2903554e63: Pushed
6c0e59fd138a: Pushed
aa0fc249df10: Pushed
f35bcec50d8c: Pushed
660f9a93104f: Pushed
53998a5033c3: Pushed
989e799e6349: Pushed
latest: digest: sha256:0be2bc125991046dc474e00d7409f19b480517ca2f4b0f23317ee1275b3d5151 size: 2199
```

### Створення docker-compose на сервері

```bash
mkdir ~/hive-project && cd ~/hive-project
```

- **docker-compose.yaml**

```yaml
version: "3.9"
name: kpi-demo

services:
  redis:
    image: redis:7
    container_name: redis
    restart: always
    ports:
      - "6379:6379"
    networks:
      - backend

  communication-control:
    # My server's address
    image: 192.168.1.141:5000/communication-control:latest
    container_name: com-control
    restart: always
    environment:
      - Redis__ConnectionString=redis:6379
    ports:
      # Changed port due to conflicts
      - "8085:8080"
    networks:
      - backend
    depends_on:
      - redis

  map-client:
    # My server's address
    image: 192.168.1.141:5000/map-client:latest
    container_name: map-client
    restart: always
    ports:
      - "8081:80"
    volumes:
      - ./config.json:/usr/share/nginx/html/config.json:ro
    networks:
      - backend
    depends_on:
      - communication-control

networks:
  backend:
    driver: bridge
```

### Підйом контейнерів

Мій сервер уже мав docker-compose модуль, тому можна підняти контейнери без попереднього налаштування

```bash
server$ sudo docker compose up -d
WARN[0000] /home/maxim/hive-project/docker-compose.yaml: the attribute `version` is obsolete, it will be ignored, please remove it to avoid potential confusion
[+] Running 3/3
 ✔ Container redis        Running  0.0s
 ✔ Container com-control  Started 1.2s
 ✔ Container map-client   Started
```

### Додаємо мітку

Після першого підйому не було знайдемо тієї самої мітки, де приземляється дрон. Виправимо це:

```bash
client$ curl -i -X POST http://192.168.1.141:8085/api/v1/hive/connect \
     -H "Content-Type: application/json" \
     -d '{
       "HiveSchema": "http",
       "HiveIP": "192.168.1.140",
       "HivePort": 8080,
       "HiveID": "hive-001"
     }'
HTTP/1.1 200 OK
Content-Type: application/json; charset=utf-8
Date: Fri, 13 Mar 2026 15:59:21 GMT
Server: Kestrel
Transfer-Encoding: chunked
api-supported-versions: 1.0

{"ConnectResult":true,"OperationalArea":{"RadiusKM":5,"InitialLocation":{"Latitude":48.69719,"Longitude":38.066246},"InitialHeight":1,"Speed":5,"TelemetryIntervalMs":30000,"PingIntervalMs":15000},"Interferences":[]}

client$ curl -i -X POST http://192.168.1.141:8085/api/v1/hive/telemetry \
     -H "Content-Type: application/json" \
     -d '{
       "HiveID": "hive-001",
       "Location": {
         "Latitude": 48.69719,
         "Longitude": 38.066246
       },
       "Speed": 5,
       "Height": 1,
       "State": 1
     }'
HTTP/1.1 200 OK
Content-Type: application/json; charset=utf-8
Date: Fri, 13 Mar 2026 16:01:57 GMT
Server: Kestrel
Transfer-Encoding: chunked
api-supported-versions: 1.0

{"Timestamp":"2026-03-13T16:01:58.0173808+00:00"}
```

## Результат

```bash
server$ sudo docker compose ps
WARN[0000] /home/maxim/hive-project/docker-compose.yaml: the attribute `version` is obsolete, it will be ignored, please remove it to avoid potential confusion
NAME          IMAGE                                             COMMAND                  SERVICE                 CREATED         STATUS         PORTS
com-control   192.168.1.141:5000/communication-control:latest   "dotnet DevOpsProjec…"   communication-control   3 minutes ago   Up 3 minutes   0.0.0.0:8085->8080/tcp, :::8085->8080/tcp
map-client    192.168.1.141:5000/map-client:latest              "/docker-entrypoint.…"   map-client              3 minutes ago   Up 3 minutes   0.0.0.0:8081->80/tcp, :::8081->80/tcp
redis         redis:7                                           "docker-entrypoint.s…"   redis                   5 minutes ago   Up 5 minutes   0.0.0.0:6379->6379/tcp, :::6379->6379/tcp

```

![alt text](image.png)
