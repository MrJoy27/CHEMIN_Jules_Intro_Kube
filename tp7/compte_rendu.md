1. Configuration générale de PostgreSQL
type: postgresql

version:
  postgresql: "16"

mode: standalone

- type : type de base de données à déployer.
- version.postgresql : version majeure de PostgreSQL.
- mode : mode de fonctionnement du cluster.
  - standalone : création d'un cluster autonome.
  - replica : création d'un cluster répliquant un autre cluster.
  - recovery : restauration d'un cluster à partir d'une source existante.
2. Nombre d'instances
cluster:
  instances: 3

C'est l'un des paramètres les plus importants. CloudNativePG va créer trois instances PostgreSQL :
- Une instance primaire (primary) permettant la lecture et l'écriture.
- Deux instances secondaires (replicas) répliquant les données de l'instance primaire.
Si l'instance primaire tombe en panne, CloudNativePG peut automatiquement promouvoir une instance secondaire en nouvelle instance primaire.

Contrairement à un simple Deployment Kubernetes, les trois instances ne sont donc pas interchangeables : elles ont des rôles différents.
3. Stockage persistant
cluster:
  storage:
    size: 8Gi
    storageClass: ""

- size : taille du volume persistant de chaque instance.
- storageClass : type de stockage utilisé par Kubernetes. Si vide, CloudNativePG s'appuie normalement sur la StorageClass par défaut.
Chaque instance possède son propre PVC (PersistentVolumeClaim).

Tu peux réduire cette valeur pour ton TP, par exemple à 1Gi.
4. Ressources CPU et mémoire
cluster:
  resources: {}

Permet de définir les requests et les limits de chaque instance PostgreSQL.

Par exemple :
cluster:
  resources:
    requests:
      cpu: 250m
      memory: 256Mi
    limits:
      cpu: 500m
      memory: 512Mi

Ces valeurs sont données à titre d'exemple pour un petit déploiement de TP.
5. Initialisation de la base de données
cluster:
  initdb: {}

Permet de configurer la création initiale de la base de données.

Par exemple, pour reprendre la base reviews de ton précédent TP :
cluster:
  initdb:
    database: reviews
    owner: admin

CloudNativePG peut automatiquement générer un Secret Kubernetes contenant les identifiants de connexion.

Il est également possible d'exécuter des commandes SQL lors de l'initialisation :
cluster:
  initdb:
    database: reviews
    owner: admin
    postInitApplicationSQL:
      - CREATE TABLE reviews (id SERIAL PRIMARY KEY, content TEXT);

6. Rolling Update
cluster:
  primaryUpdateMethod: switchover
  primaryUpdateStrategy: unsupervised

Cela rejoint directement ce que tu as étudié précédemment sur les Rolling Updates.

CloudNativePG met d'abord à jour les instances secondaires, puis s'occupe de l'instance primaire.
- switchover : bascule du rôle primaire vers une instance secondaire déjà mise à jour.
- restart : redémarrage de l'instance primaire.
- unsupervised : mise à jour automatique.
- supervised : intervention manuelle nécessaire pour terminer la mise à jour du primaire.
7. Réplication synchrone
cluster:
  postgresql:
    synchronous: {}

Permet de configurer la réplication synchrone entre les instances PostgreSQL.

Par défaut, la réplication est asynchrone.

Avec une réplication synchrone, une transaction peut attendre la confirmation d'une ou plusieurs instances secondaires avant d'être validée.

Cela améliore les garanties de conservation des données, mais peut augmenter la latence des écritures.



helm lint ./backend-app
==> Linting ./backend-app
[INFO] Chart.yaml: icon is recommended

1 chart(s) linted, 0 chart(s) failed


helm install ma-release ./backend-app
NAME: ma-release
LAST DEPLOYED: Mon Nov 30 09:01:39 2026
NAMESPACE: user-jchemin
STATUS: deployed
REVISION: 1
DESCRIPTION: Install complete
TEST SUITE: None

kubectl get pods
NAME                                              READY   STATUS    RESTARTS      AGE
ma-release-backend-app-backend-7866cdc884-pgjhx   0/1     Error     3 (73s ago)   2m37s
vscode-python-546216-0                            1/1     Running   0             19m

C'est attendu: 
kubectl logs deployment/ma-release-backend-app-backend
Traceback (most recent call last):
  File "app.py", line 70, in <module>
    init_tables()
  File "app.py", line 16, in init_tables
    conn = psycopg2.connect(host=DB_HOST,database=DB, user=DB_USER, password=DB_PASSWORD)
  File "/usr/local/lib/python3.6/site-packages/psycopg2/__init__.py", line 122, in connect
    conn = _connect(dsn, connection_factory=connection_factory, **kwasync)
psycopg2.OperationalError: could not translate host name "postgresql" to address: Name or service not known

helm dependency update ./backend-app
Hang tight while we grab the latest from your chart repositories...
...Successfully got an update from the "cnpg" chart repository
Update Complete. ⎈Happy Helming!⎈
Saving 1 charts
Downloading cluster from repo https://cloudnative-pg.github.io/charts
Deleting outdated charts

cluster-0.90.tgz et Chart.lock ont été crées.

Chart.lock fixe la version exacte des dépendances installées et le tgz est le téléchargment du service

kubectl get deployments,clusters,svc,pods
NAME                                             READY   UP-TO-DATE   AVAILABLE   AGE
deployment.apps/ma-release-backend-app-backend   1/1     1            1           30m

NAME                                               AGE     INSTANCES   READY   STATUS                     PRIMARY
cluster.postgresql.cnpg.io/ma-release-postgresql   2m14s   1           1       Cluster in healthy state   ma-release-postgresql-1

NAME                                     TYPE        CLUSTER-IP      EXTERNAL-IP   PORT(S)    AGE
service/ma-release-backend-app-backend   ClusterIP   10.233.29.250   <none>        5000/TCP   30m
service/ma-release-postgresql-r          ClusterIP   10.233.10.104   <none>        5432/TCP   2m14s
service/ma-release-postgresql-ro         ClusterIP   10.233.44.41    <none>        5432/TCP   2m14s
service/ma-release-postgresql-rw         ClusterIP   10.233.46.198   <none>        5432/TCP   2m14s
service/vscode-python-546216             ClusterIP   None            <none>        8080/TCP   47m

NAME                                                  READY   STATUS    RESTARTS       AGE
pod/ma-release-backend-app-backend-655667f96d-2qq22   1/1     Running   1 (107s ago)   2m14s
pod/ma-release-postgresql-1                           1/1     Running   0              112s
pod/vscode-python-546216-0                            1/1     Running   0              47m


kubectl get secrets | grep postgresql
ma-release-postgresql-app                    kubernetes.io/basic-auth   11     2m52s
ma-release-postgresql-ca                     Opaque                     2      2m52s
ma-release-postgresql-replication            kubernetes.io/tls          2      2m52s
ma-release-postgresql-server                 kubernetes.io/tls          2      2m52s
ma-release-postgresql-superuser              kubernetes.io/basic-auth   11     2m52s

kubectl logs deployment/ma-release-backend-app-backend
 * Serving Flask app 'app' (lazy loading)
 * Environment: production
   WARNING: This is a development server. Do not use it in a production deployment.
   Use a production WSGI server instead.
 * Debug mode: off
 * Running on all addresses.
   WARNING: This is a development server. Do not use it in a production deployment.
 * Running on http://10.233.127.25:5000/ (Press CTRL+C to quit)

 kubectl get pods
NAME                                              READY   STATUS    RESTARTS      AGE
ma-release-backend-app-backend-655667f96d-2qq22   1/1     Running   1 (17m ago)   18m
ma-release-backend-app-backend-655667f96d-dbzxl   1/1     Running   0             3m49s
ma-release-postgresql-1                           1/1     Running   0             17m
vscode-python-546216-0                            1/1     Running   0             62m
onyxia@vscode-python-546216-0:~/work/CHEMIN_Jules_Intro_Kube/tp7$ helm history ma-release
REVISION        UPDATED                         STATUS          CHART                   APP VERSION     DESCRIPTION     
1               Mon Nov 30 09:01:39 2026        superseded      backend-app-0.1.0       1.1             Install complete
2               Mon Nov 30 09:30:03 2026        superseded      backend-app-0.2.0       1.1             Upgrade complete
3               Mon Nov 30 09:44:21 2026        deployed        backend-app-0.2.0       1.1             Upgrade complete

helm rollback ma-release 2
Rollback was a success! Happy Helming!

kubectl get pods
NAME                                              READY   STATUS    RESTARTS      AGE
ma-release-backend-app-backend-655667f96d-2qq22   1/1     Running   1 (21m ago)   22m
ma-release-postgresql-1                           1/1     Running   0             21m
vscode-python-546216-0                            1/1     Running   0             67m

helm history ma-release
REVISION        UPDATED                         STATUS          CHART                   APP VERSION     DESCRIPTION     
1               Mon Nov 30 09:01:39 2026        superseded      backend-app-0.1.0       1.1             Install complete
2               Mon Nov 30 09:30:03 2026        superseded      backend-app-0.2.0       1.1             Upgrade complete
3               Mon Nov 30 09:44:21 2026        superseded      backend-app-0.2.0       1.1             Upgrade complete
4               Mon Nov 30 09:49:35 2026        deployed        backend-app-0.2.0       1.1             Rollback to 2   

helm upgrade ma-release ./backend-app -f values-prod.yaml
Release "ma-release" has been upgraded. Happy Helming!
NAME: ma-release
LAST DEPLOYED: Mon Nov 30 09:55:28 2026
NAMESPACE: user-jchemin
STATUS: deployed
REVISION: 5

kubectl get pods
NAME                                              READY   STATUS    RESTARTS      AGE
ma-release-backend-app-backend-655667f96d-2qq22   1/1     Running   1 (25m ago)   25m
ma-release-backend-app-backend-655667f96d-bd8vk   1/1     Running   0             9s
ma-release-backend-app-backend-655667f96d-njkqz   1/1     Running   0             9s
ma-release-postgresql-1                           1/1     Running   0             25m
vscode-python-546216-0                            1/1     Running   0             70m

 kubectl get cluster
NAME                    AGE   INSTANCES   READY   STATUS                     PRIMARY
ma-release-postgresql   26m   1           1       Cluster in healthy state   ma-release-postgresql-1

tout va bien !!