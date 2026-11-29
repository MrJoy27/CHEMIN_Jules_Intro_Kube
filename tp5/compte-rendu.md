## 1. Mise en place des probes

Tout d'abord, on modifie l'application créée au TP1 en rajoutant l'endpoint /health. Il suffit de refaire le même procédé que durant ce TP pour uploader une nouvelle version sur Docker Hub (2.0).

Une fois déployée, on rajoute des probes dans le fichier deployment.yaml, puis on déploie l'application. Les probes sont des requêtes que va faire l'application à certains intervalles.

On en ajoute deux :

- Une readiness probe, qui checke si le conteneur reçoit bien les requêtes et retire le pod si cela ne fonctionne plus.
- Une liveness probe, qui vérifie si le conteneur fonctionne toujours et le redémarre à partir de plusieurs échecs.

La liveness est initialisée à 10 s, contrairement à la readiness, pour laisser le temps au conteneur de démarrer.

Lorsqu'on lance le Service, on remarque que les pods sont lancés et que RESTARTS = 0, ce qui suppose que la condition de liveness est passée.

```
kubectl get pods

NAME                                    READY   STATUS    RESTARTS   AGE
mon-api-deployment-6dfbccdfcf-9rgz7      1/1     Running   0          106s
mon-api-deployment-6dfbccdfcf-k5bdr      1/1     Running   0          106s
mon-api-deployment-6dfbccdfcf-m4lxs      1/1     Running   0          106s
```

Lorsqu'on ouvre les logs, on voit bien que des appels en boucle sont faits par les probes à l'API pour vérifier qu'elle fonctionne bien.

```
kubectl logs mon-api-deployment-6dfbccdfcf-9rgz7

INFO:     Started server process [1]
INFO:     Waiting for application startup.
INFO:     Application startup complete.
INFO:     Uvicorn running on http://0.0.0.0:8000 (Press CTRL+C to quit)
INFO:     192.168.253.173:44526 - "GET /health HTTP/1.1" 200 OK
INFO:     192.168.253.173:52960 - "GET /health HTTP/1.1" 200 OK
INFO:     192.168.253.173:52966 - "GET /health HTTP/1.1" 200 OK
INFO:     192.168.253.173:39458 - "GET /health HTTP/1.1" 200 OK
INFO:     192.168.253.173:39466 - "GET /health HTTP/1.1" 200 OK
INFO:     192.168.253.173:39476 - "GET /health HTTP/1.1" 200 OK
INFO:     192.168.253.173:57884 - "GET /health HTTP/1.1" 200 OK
INFO:     192.168.253.173:57890 - "GET /health HTTP/1.1" 200 OK
INFO:     192.168.253.173:57904 - "GET /health HTTP/1.1" 200 OK
INFO:     192.168.253.173:40560 - "GET /health HTTP/1.1" 200 OK
INFO:     192.168.253.173:40574 - "GET /health HTTP/1.1" 200 OK
INFO:     192.168.253.173:40590 - "GET /health HTTP/1.1" 200 OK
INFO:     192.168.253.173:41466 - "GET /health HTTP/1.1" 200 OK
```

---

## 2. Mise en place du RollingUpdate

On remodifie notre image Docker en créant une version 2.1 pour ajouter un nouvel endpoint. Il faut préciser dans le YAML qu'on utilise une stratégie de type RollingUpdate.

On précise qu'on souhaite :

- maxSurge: 1, c'est-à-dire qu'on autorise Kubernetes à créer un pod en plus par rapport à précédemment.
- maxUnavailable: 0, c'est-à-dire qu'on ne souhaite avoir aucun réplica indisponible durant la mise à jour.

On applique la mise à jour au Deployment avec :

```
kubectl apply -f deployment.yaml

deployment.apps/mon-api-deployment configured
```

On peut utiliser rollout pour voir l'évolution de la mise à jour.

```
kubectl rollout status deployment/mon-api-deployment

Waiting for deployment "mon-api-deployment" rollout to finish: 2 out of 3 new replicas have been updated...
Waiting for deployment "mon-api-deployment" rollout to finish: 2 out of 3 new replicas have been updated...
Waiting for deployment "mon-api-deployment" rollout to finish: 2 out of 3 new replicas have been updated...
Waiting for deployment "mon-api-deployment" rollout to finish: 1 old replicas are pending termination...
Waiting for deployment "mon-api-deployment" rollout to finish: 1 old replicas are pending termination...
Waiting for deployment "mon-api-deployment" rollout to finish: 1 old replicas are pending termination...
deployment "mon-api-deployment" successfully rolled out
```

En faisant kubectl get pods -w, on peut regarder plus en détail comment la mise à jour se passe :

```
kubectl get pods -w

NAME                                    READY   STATUS              RESTARTS   AGE

# Nos trois pods initiaux
mon-api-deployment-6dfbccdfcf-9rgz7      1/1     Running             0          108m
mon-api-deployment-6dfbccdfcf-k5bdr      1/1     Running             0          108m
mon-api-deployment-6dfbccdfcf-m4lxs      1/1     Running             0          108m

# On crée un nouveau pod
mon-api-deployment-59c5bf85d6-lmkjs      0/1     Pending             0          0s
mon-api-deployment-59c5bf85d6-lmkjs      0/1     Pending             0          0s

# On lance le nouveau pod
mon-api-deployment-59c5bf85d6-lmkjs      0/1     ContainerCreating   0          0s
mon-api-deployment-59c5bf85d6-lmkjs      0/1     ContainerCreating   0          2s
mon-api-deployment-59c5bf85d6-lmkjs      0/1     Running             0          19s
mon-api-deployment-59c5bf85d6-lmkjs      1/1     Running             0          24s

# On supprime un des trois réplicas initiaux
mon-api-deployment-6dfbccdfcf-k5bdr      1/1     Terminating         0          109m
mon-api-deployment-6dfbccdfcf-k5bdr      1/1     Terminating         0          109m

# On crée un deuxième pod
mon-api-deployment-59c5bf85d6-s6gkv      0/1     Pending             0          0s
mon-api-deployment-59c5bf85d6-s6gkv      0/1     Pending             0          0s

# On le lance
mon-api-deployment-59c5bf85d6-s6gkv      0/1     ContainerCreating   0          0s
mon-api-deployment-59c5bf85d6-s6gkv      0/1     ContainerCreating   0          1s

# Premier pod initial supprimé
mon-api-deployment-6dfbccdfcf-k5bdr      0/1     Completed           0          110m
mon-api-deployment-6dfbccdfcf-k5bdr      0/1     Completed           0          110m
mon-api-deployment-6dfbccdfcf-k5bdr      0/1     Completed           0          110m
mon-api-deployment-59c5bf85d6-s6gkv      0/1     Running             0          3s
mon-api-deployment-59c5bf85d6-s6gkv      1/1     Running             0          9s

# On supprime un deuxième pod initial
mon-api-deployment-6dfbccdfcf-9rgz7      1/1     Terminating         0          110m
mon-api-deployment-6dfbccdfcf-9rgz7      1/1     Terminating         0          110m

# On crée un troisième pod
mon-api-deployment-59c5bf85d6-25sjn      0/1     Pending             0          0s
mon-api-deployment-59c5bf85d6-25sjn      0/1     Pending             0          0s

# On lance le troisième pod
mon-api-deployment-59c5bf85d6-25sjn      0/1     ContainerCreating   0          0s

# Deuxième pod initial supprimé
mon-api-deployment-6dfbccdfcf-9rgz7      0/1     Completed           0          110m
mon-api-deployment-59c5bf85d6-25sjn      0/1     ContainerCreating   0          1s
mon-api-deployment-6dfbccdfcf-9rgz7      0/1     Completed           0          110m
mon-api-deployment-6dfbccdfcf-9rgz7      0/1     Completed           0          110m

# Troisième pod créé, on a trois réplicas mis à jour
mon-api-deployment-59c5bf85d6-25sjn      0/1     Running             0          2s
mon-api-deployment-59c5bf85d6-25sjn      1/1     Running             0          7s

# On supprime le troisième pod initial
mon-api-deployment-6dfbccdfcf-m4lxs      1/1     Terminating         0          110m
mon-api-deployment-6dfbccdfcf-m4lxs      1/1     Terminating         0          110m
mon-api-deployment-6dfbccdfcf-m4lxs      0/1     Completed           0          110m
mon-api-deployment-6dfbccdfcf-m4lxs      0/1     Completed           0          110m
mon-api-deployment-6dfbccdfcf-m4lxs      0/1     Completed           0          110m
```