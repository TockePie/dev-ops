# Лабораторна робота №3

## Відомості

### Мета

Навчитися розгортати застосунок за допомогою контейнеризації в Docker-контейнер, опанувати роботу з образами, мережами та налаштуванням взаємодії між сервісами.

## Діаграма розгортання

На діаграмі зображено архітектуру системи в середовищі Linux. Використання нативної мережі дозволяє API контейнеру звертатися до бази даних Redis через.

```plantuml
@startuml
!theme plain
skinparam componentStyle uml2
skinparam shadowing false
scale 0.55

title Діаграма розгортання ЛР №3 (Linux Environment)

node "Користувацька машина" as ClientPC {
    component [Web Browser] as Browser
}

node "Docker Host (Linux OS)" as LinuxHost {

    node "Network: Bridge" {
        component "ui-container (Nginx)" <<Docker>> as UI {
            port 80
        }

        component "redis-container" <<Docker>> as Redis {
            port 6379
        }
    }

    node "Network: Host" {
        component "api-container (.NET API)" <<Docker>> as API {
            port 8080
        }
    }
}

Browser --> UI : HTTP (Port 8081:80)
Browser --> API : REST API (Port 8080)
API --> Redis : Redis Protocol (Port 6379)
API ..> UI : static config via config.json

note right of UI
  Надає статичні файли (React/Vue/JS)
  через проксі-порт 8081
end note

note right of API
  Працює в режимі --network host
  для прямого доступу до Redis
end note

@enduml
```

## Хід роботи

### Налаштування проєкту

```bash
docker run --name redis -d -p 6379:6379 redis

cd src/MapClient
npm install
npm run dev

cd ../..

cd src/CommunicationControl
dotnet run  --project DevOpsProject/DevOpsProject.CommunicationControl.API.csproj
dotnet run  --project DevOpsProject.HiveMind.API/DevOpsProject.HiveMind.API.csproj
```

### Контейнеризація та запуск API

```bash
cd src/CommunicationControl/DevOpsProject
dotnet publish -c Release -o ./published
docker build -t communication-control .
docker run -d --name api-container --network host communication-control
```

### Контейнеризація та запуск UI

```bash
cd ../../MapClient
npm run build
docker build -t map-client .
docker run -d -p 8081:80 --name ui-container map-client
```

## Результат

```bash
$ docker ps
CONTAINER ID   IMAGE                   COMMAND                  CREATED       STATUS         PORTS                                         NAMES
88654d296cea   map-client              "/docker-entrypoint.…"   2 hours ago   Up 2 minutes   0.0.0.0:8081->80/tcp, [::]:8081->80/tcp       ui-container
afbb91b69fe6   communication-control   "dotnet DevOpsProjec…"   2 hours ago   Up 2 minutes                                                 api-container
cca264c6d049   redis                   "docker-entrypoint.s…"   3 hours ago   Up 2 minutes   0.0.0.0:6379->6379/tcp, [::]:6379->6379/tcp   redis
```

![alt text](image.png)
