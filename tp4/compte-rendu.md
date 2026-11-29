J'ai rencontré un peu plus de difficultés sur ce TP que sur les précédents.

## Mise en place du StatefulSet

Tout d'abord, pour initialiser un StatefulSet, il faut modifier le fichier .yaml. Il y a plusieurs points auxquels il faut faire attention :

- Premièrement, il faut veiller à réclamer suffisamment d'espace de stockage. J'avais initialement réclamé 10Mi, mais ce n'est pas suffisant au vu de l'ensemble des fichiers créés lors de l'initialisation de PostgreSQL.
- Il n'y a plus de Deployment PostgreSQL, puisqu'on l'a remplacé par un StatefulSet. Cependant, il y a deux Services différents :
  - Un **Service classique**, pour permettre au backend de communiquer avec PostgreSQL.
  - Un **Service Headless**, qui permet de gérer l'identité réseau des pods du StatefulSet.

## Vérification de la persistance des données

On constate ensuite que notre StatefulSet fonctionne bien. On supprime le pod postgres-0 avec la commande suivante :

```bash
kubectl delete pod postgres-0
```

On vérifie ensuite l'état des pods :

```bash
kubectl get pods
```

```text
NAME         READY   STATUS    RESTARTS   AGE
postgres-0   1/1     Running   0          2m8s
```

Le pod est automatiquement recréé par le StatefulSet et retrouve son PVC (*PersistentVolumeClaim*).

On remarque que les données ont été conservées malgré la suppression du pod. On a donc maintenant une **persistance des données**.

## Sécurisation du conteneur

L'option suivante, définie dans le securityContext :

```yaml
securityContext:
  readOnlyRootFilesystem: true
```

impose que le système de fichiers racine du conteneur soit uniquement accessible en lecture.

C'est une bonne pratique de sécurité, car cela empêche un potentiel attaquant de modifier les fichiers du système de fichiers racine.

## Utilisation d'un emptyDir

Lorsqu'on active l'option readOnlyRootFilesystem, il peut être nécessaire de créer un emptyDir, car certaines applications ont besoin d'écrire des fichiers temporaires.

```yaml
volumes:
- name: tmp
  emptyDir: {}
```

On monte alors ce volume dans le répertoire /tmp du conteneur :

```yaml
volumeMounts:
- name: tmp
  mountPath: /tmp
```

Cela permet à l'application d'écrire ses fichiers temporaires tout en conservant un système de fichiers racine en lecture seule.

Contrairement au PVC, l'emptyDir n'a pas vocation à stocker des données de manière permanente. Son contenu est supprimé lorsque le pod est supprimé.