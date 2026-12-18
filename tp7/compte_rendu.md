# TP7 sur Helm

TP plus difficile que les autres TP.

## Création du chart Helm

On installe les dépendances comme indiqué dans l'énoncé. Puis, on utilise `helm create backend-app` pour créer l'arborescence de fichiers. On supprime les différents fichiers à supprimer. On update ensuite les différents fichiers à updater : `values.yaml`, `deployment.yaml` et `service.yaml`. C'est assez compliqué. J'ai dû pas mal m'aider de LLMs pour comprendre ce qui était utile ou non.

Une fois les différents fichiers modifiés, on peut faire :

```
helm lint ./backend-app
==> Linting ./backend-app
[INFO] Chart.yaml: icon is recommended

1 chart(s) linted, 0 chart(s) failed
```

Il faut d'abord linter avant d'installer. Le lintage, c'est Helm qui vérifie que tout est cohérent avant d'installer.

## Installation de l'application

On peut ensuite installer l'application en faisant un `helm install` :

```
helm install ma-release ./backend-app
NAME: ma-release
LAST DEPLOYED: Mon Nov 30 09:01:39 2026
NAMESPACE: user-jchemin
STATUS: deployed
REVISION: 1
DESCRIPTION: Install complete
TEST SUITE: None
```

Le pod se met pourtant en `Error`. Pourquoi ?

```
kubectl get pods
NAME                                              READY   STATUS    RESTARTS      AGE
ma-release-backend-app-backend-7866cdc884-pgjhx     0/1     Error     3 (73s ago)   2m37s
vscode-python-546216-0                              1/1     Running   0             19m
```

C'est attendu, on n'a en fait pas créé de service SQL donc psycopg n'arrive pas à trouver postgresql.

```
kubectl logs deployment/ma-release-backend-app-backend
Traceback (most recent call last):
  File "app.py", line 70, in <module>
    init_tables()
  File "app.py", line 16, in init_tables
    conn = psycopg2.connect(host=DB_HOST,database=DB, user=DB_USER, password=DB_PASSWORD)
  File "/usr/local/lib/python3.6/site-packages/psycopg2/__init__.py", line 122, in connect
    conn = _connect(dsn, connection_factory=connection_factory, **kwasync)
psycopg2.OperationalError: could not translate host name "postgresql" to address: Name or service not known
```

## Ajout de CloudNativePG

On va donc connecter l'appli à un chart CloudNativePG en modifiant le `Chart.yaml`, le `values.yaml` et le `deployment.yaml`. On exécute ensuite :

```
helm dependency update ./backend-app
Hang tight while we grab the latest from your chart repositories...
...Successfully got an update from the "cnpg" chart repository
Update Complete. ⎈Happy Helming!⎈
Saving 1 charts
Downloading cluster from repo https://cloudnative-pg.github.io/charts
Deleting outdated charts
```

`cluster-0.90.tgz` et `Chart.lock` ont été créés.

`Chart.lock` fixe la version exacte des dépendances installées et le `.tgz` est le téléchargement du service.

```
kubectl get deployments,clusters,svc,pods
NAME                                             READY   UP-TO-DATE   AVAILABLE   AGE
deployment.apps/ma-release-backend-app-backend    1/1     1            1           30m

NAME                                               AGE     INSTANCES   READY   STATUS                     PRIMARY
cluster.postgresql.cnpg.io/ma-release-postgresql   2m14s   1           1       Cluster in healthy state   ma-release-postgresql-1

NAME                                     TYPE        CLUSTER-IP      EXTERNAL-IP   PORT(S)    AGE
service/ma-release-backend-app-backend    ClusterIP   10.233.29.250   <none>        5000/TCP   30m
service/ma-release-postgresql-r           ClusterIP   10.233.10.104   <none>        5432/TCP   2m14s
service/ma-release-postgresql-ro          ClusterIP   10.233.44.41    <none>        5432/TCP   2m14s
service/ma-release-postgresql-rw          ClusterIP   10.233.46.198   <none>        5432/TCP   2m14s
service/vscode-python-546216              ClusterIP   None            <none>        8080/TCP   47m

NAME                                                  READY   STATUS    RESTARTS       AGE
pod/ma-release-backend-app-backend-655667f96d-2qq22     1/1     Running   1 (107s ago)   2m14s
pod/ma-release-postgresql-1                            1/1     Running   0              112s
pod/vscode-python-546216-0                             1/1     Running   0              47m
```

On constate ensuite que les différents pods et clusters ont bien été créés comme voulu et fonctionnent bien.

Les secrets ont aussi été convenablement créés.

```
kubectl get secrets | grep postgresql
ma-release-postgresql-app                    kubernetes.io/basic-auth   11     2m52s
ma-release-postgresql-ca                     Opaque                     2      2m52s
ma-release-postgresql-replication            kubernetes.io/tls          2      2m52s
ma-release-postgresql-server                 kubernetes.io/tls          2      2m52s
ma-release-postgresql-superuser              kubernetes.io/basic-auth   11     2m52s
```

Et les logs montrent que l'application fonctionne convenablement.

```
kubectl logs deployment/ma-release-backend-app-backend
 * Serving Flask app 'app' (lazy loading)
 * Environment: production
   WARNING: This is a development server. Do not use it in a production deployment.
   Use a production WSGI server instead.
 * Debug mode: off
 * Running on all addresses.
   WARNING: This is a development server. Do not use it in a production deployment.
 * Running on http://10.233.127.25:5000/ (Press CTRL+C to quit)
```

## Modification du nombre de réplicas

On a modifié l'application pour qu'il y ait deux réplicas du backend.

```
kubectl get pods
NAME                                              READY   STATUS    RESTARTS      AGE
ma-release-backend-app-backend-655667f96d-2qq22     1/1     Running   1 (17m ago)   18m
ma-release-backend-app-backend-655667f96d-dbzxl     1/1     Running   0             3m49s
ma-release-postgresql-1                            1/1     Running   0             17m
vscode-python-546216-0                              1/1     Running   0             62m
```

```
helm history ma-release
REVISION        UPDATED                         STATUS          CHART                   APP VERSION     DESCRIPTION
1               Mon Nov 30 09:01:39 2026        superseded      backend-app-0.1.0       1.1             Install complete
2               Mon Nov 30 09:30:03 2026        superseded      backend-app-0.2.0       1.1             Upgrade complete
3               Mon Nov 30 09:44:21 2026        deployed        backend-app-0.2.0       1.1             Upgrade complete
```

Dans l'historique, on remarque bien la mise à jour de l'application.

## Rollback

Ensuite, on rollback pour retourner à une ancienne version avec un seul réplica.

```
helm rollback ma-release 2
Rollback was a success! Happy Helming!
```

Le nombre de réplicas est bien repassé à 1 :

```
kubectl get pods
NAME                                              READY   STATUS    RESTARTS      AGE
ma-release-backend-app-backend-655667f96d-2qq22     1/1     Running   1 (21m ago)   22m
ma-release-postgresql-1                            1/1     Running   0             21m
vscode-python-546216-0                              1/1     Running   0             67m
```

L'historique est bien mis à jour.

```
helm history ma-release
REVISION        UPDATED                         STATUS          CHART                   APP VERSION     DESCRIPTION
1               Mon Nov 30 09:01:39 2026        superseded      backend-app-0.1.0       1.1             Install complete
2               Mon Nov 30 09:30:03 2026        superseded      backend-app-0.2.0       1.1             Upgrade complete
3               Mon Nov 30 09:44:21 2026        superseded      backend-app-0.2.0       1.1             Upgrade complete
4               Mon Nov 30 09:49:35 2026        deployed        backend-app-0.2.0       1.1             Rollback to 2
```

## Utilisation du fichier values-prod.yaml

On passe maintenant à trois réplicas en utilisant le fichier `values-prod.yaml`.

```
helm upgrade ma-release ./backend-app -f values-prod.yaml
Release "ma-release" has been upgraded. Happy Helming!
NAME: ma-release
LAST DEPLOYED: Mon Nov 30 09:55:28 2026
NAMESPACE: user-jchemin
STATUS: deployed
REVISION: 5
```

Il y a bien trois réplicas et un unique cluster :

```
kubectl get pods
NAME                                              READY   STATUS    RESTARTS      AGE
ma-release-backend-app-backend-655667f96d-2qq22     1/1     Running   1 (25m ago)   25m
ma-release-backend-app-backend-655667f96d-bd8vk     1/1     Running   0             9s
ma-release-backend-app-backend-655667f96d-njkqz     1/1     Running   0             9s
ma-release-postgresql-1                            1/1     Running   0             25m
vscode-python-546216-0                              1/1     Running   0             70m
```

```
kubectl get cluster
NAME                    AGE   INSTANCES   READY   STATUS                     PRIMARY
ma-release-postgresql   26m   1           1       Cluster in healthy state   ma-release-postgresql-1
```