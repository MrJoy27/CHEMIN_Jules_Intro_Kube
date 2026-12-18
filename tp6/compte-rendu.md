# TP6

C'est un TP où il fallait ajouter différents éléments à l'application 3-tier.

## Création d'un secret

Il fallait d'abord créer un secret. C'est bien fait dans `secret.yaml` et le secret est appelé dans `deployment.yaml`.

```
kubectl get secrets
NAME               TYPE     DATA   AGE
postgres-secret    Opaque   2      2m14s
```

## Ajout d'un init container

Un init container a aussi été ajouté dans le `deployment.yaml`. La requête SQL a été écrite à l'aide d'un LLM.

Lorsqu'on lance l'application, on voit bien que la page reviews n'est pas vide, cela veut dire que notre init container fonctionne bien.

## Ajout des probes

On crée également des probes, comme cela avait déjà été fait dans le debuglab1.

## Définition des ressources

On définit des ressources minimales pour chaque service.

## Headless Service

Le headless-service avait déjà été implémenté dans les TP précédents.