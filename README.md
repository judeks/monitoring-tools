# monitoring-tools

Listedes outils pour le monitoring des applications

## Configurer le driver docker
- Identifier le processeur
```sh
   dpkg --print-architecture
   
```

- Installer le driver 
``` sh 
    docker plugin install grafana/loki-docker-driver:3.3.3-arm64 --alias loki
   --grant-all-permissions
   systemctl restart docker

```
-- Envoyer tous les logs docker vers grafana via loki
   Change the default logging driver
   tous les conconteneur transmis vers loki
```sh
   vim /etc/docker/daemon.json
    {
        "debug": true,
        "log-driver": "loki",
        "log-opts": {
            "loki-external-labels": "env=pic",
            "loki-url": "https://localhost:3001/loki/api/v1/push",
            "loki-batch-size": "400",
            "loki-retries": 2,
            "loki-max-backoff": "800s",
            "loki-timeout":"1s",
            "keep-file": "true",
            "mode":"non-blocking"
        }
    }
```

```Pour chaque conteneur envoyer les logs
```