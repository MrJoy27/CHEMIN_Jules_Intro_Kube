On modifie d'abord le depolyment.yaml en ajoutant des ressources
kubectl top pods
NAME                                          CPU(cores)   MEMORY(bytes)   
backend-3-tier-deployment-5f45d67cc6-gbmjv    1m           21Mi            
backend-3-tier-deployment-5f45d67cc6-gf9xq    1m           24Mi            
backend-3-tier-deployment-5f45d67cc6-tcffd    1m           21Mi            
frontend-3-tier-deployment-579fcf8556-5mngk   1m           22Mi            
frontend-3-tier-deployment-579fcf8556-bj9ct   1m           22Mi            
frontend-3-tier-deployment-579fcf8556-hgxw5   1m           23Mi            
postgres-0                                    2m           19Mi            
vscode-python-546216-0                        37m          1087Mi 

kubectl apply -f hpa.yaml
horizontalpodautoscaler.autoscaling/backend-hpa created
 kubectl get hpa
NAME          REFERENCE                              TARGETS              MINPODS   MAXPODS   REPLICAS   AGE
backend-hpa   Deployment/backend-3-tier-deployment   cpu: <unknown>/70%   3         10        0          9s

kubectl run load-generator --image=busybox --restart=Never --   /bin/sh -c "while true; do wget -q -O- http://backend:5000/; done"


kubectl get hpa --watch
NAME          REFERENCE                              TARGETS       MINPODS   MAXPODS   REPLICAS   AGE
backend-hpa   Deployment/backend-3-tier-deployment   cpu: 1%/70%   3         10        3          10m
backend-hpa   Deployment/backend-3-tier-deployment   cpu: 132%/70%   3         10        3          11m
backend-hpa   Deployment/backend-3-tier-deployment   cpu: 150%/70%   3         10        6          11m
backend-hpa   Deployment/backend-3-tier-deployment   cpu: 139%/70%   3         10        6          11m
backend-hpa   Deployment/backend-3-tier-deployment   cpu: 76%/70%    3         10        6          12m
backend-hpa   Deployment/backend-3-tier-deployment   cpu: 97%/70%    3         10        6          12m
backend-hpa   Deployment/backend-3-tier-deployment   cpu: 105%/70%   3         10        9          12m
backend-hpa   Deployment/backend-3-tier-deployment   cpu: 95%/70%    3         10        9          12m
backend-hpa   Deployment/backend-3-tier-deployment   cpu: 54%/70%    3         10        9          13m

kubectl get pods --watch
NAME                                          READY   STATUS    RESTARTS   AGE
backend-3-tier-deployment-5f45d67cc6-2ccf7    1/1     Running   0          18s
backend-3-tier-deployment-5f45d67cc6-gbmjv    1/1     Running   0          17m
backend-3-tier-deployment-5f45d67cc6-gf9xq    1/1     Running   0          17m
backend-3-tier-deployment-5f45d67cc6-pk964    1/1     Running   0          18s
backend-3-tier-deployment-5f45d67cc6-q6zl9    1/1     Running   0          18s
backend-3-tier-deployment-5f45d67cc6-tcffd    1/1     Running   0          17m
frontend-3-tier-deployment-579fcf8556-5mngk   1/1     Running   0          17m
frontend-3-tier-deployment-579fcf8556-bj9ct   1/1     Running   0          17m
frontend-3-tier-deployment-579fcf8556-hgxw5   1/1     Running   0          17m
load-generator                                1/1     Running   0          61s
postgres-0                                    1/1     Running   0          17m
vscode-python-546216-0                        1/1     Running   0          4h53m
backend-3-tier-deployment-5f45d67cc6-bmqqd    0/1     Pending   0          0s
backend-3-tier-deployment-5f45d67cc6-bmqqd    0/1     Pending   0          0s
backend-3-tier-deployment-5f45d67cc6-vnvzh    0/1     Pending   0          0s
backend-3-tier-deployment-5f45d67cc6-7fzbd    0/1     Pending   0          0s
backend-3-tier-deployment-5f45d67cc6-vnvzh    0/1     Pending   0          0s
backend-3-tier-deployment-5f45d67cc6-bmqqd    0/1     ContainerCreating   0          0s
backend-3-tier-deployment-5f45d67cc6-7fzbd    0/1     Pending             0          0s
backend-3-tier-deployment-5f45d67cc6-7fzbd    0/1     ContainerCreating   0          1s
backend-3-tier-deployment-5f45d67cc6-vnvzh    0/1     ContainerCreating   0          1s
backend-3-tier-deployment-5f45d67cc6-7fzbd    0/1     ContainerCreating   0          1s
backend-3-tier-deployment-5f45d67cc6-7fzbd    1/1     Running             0          2s
backend-3-tier-deployment-5f45d67cc6-vnvzh    0/1     ContainerCreating   0          2s
backend-3-tier-deployment-5f45d67cc6-bmqqd    0/1     ContainerCreating   0          2s
backend-3-tier-deployment-5f45d67cc6-vnvzh    1/1     Running             0          2s
backend-3-tier-deployment-5f45d67cc6-bmqqd    1/1     Running             0          3s
backend-3-tier-deployment-5f45d67cc6-2ccf7    1/1     Running             0          66s
backend-3-tier-deployment-5f45d67cc6-q6zl9    1/1     Running             0          70s
backend-3-tier-deployment-5f45d67cc6-pk964    1/1     Running             0          78s
backend-3-tier-deployment-5f45d67cc6-vnvzh    1/1     Running             0          70s
backend-3-tier-deployment-5f45d67cc6-bmqqd    1/1     Running             0          72s
backend-3-tier-deployment-5f45d67cc6-7fzbd    1/1     Running             0          80s

kubectl delete pod load-generator
pod "load-generator" deleted from user-jchemin namespace

load-generator                                1/1     Terminating         0          3m44s
load-generator                                1/1     Terminating         0          3m44s
load-generator                                0/1     Error               0          4m15s
load-generator                                0/1     Error               0          4m16s
load-generator                                0/1     Error               0          4m16s

backend-hpa   Deployment/backend-3-tier-deployment   cpu: 71%/70%    3         10        9          14m
backend-hpa   Deployment/backend-3-tier-deployment   cpu: 37%/70%    3         10        9          15m
backend-hpa   Deployment/backend-3-tier-deployment   cpu: 2%/70%     3         10        9          15m
backend-hpa   Deployment/backend-3-tier-deployment   cpu: 1%/70%     3         10        9          15m

kubectl get hpa --watch
NAME          REFERENCE                              TARGETS       MINPODS   MAXPODS   REPLICAS   AGE
backend-hpa   Deployment/backend-3-tier-deployment   cpu: 1%/70%   3         10        9          18m
backend-hpa   Deployment/backend-3-tier-deployment   cpu: 1%/70%   3         10        9          20m
backend-hpa   Deployment/backend-3-tier-deployment   cpu: 1%/70%   3         10        5          20m
backend-hpa   Deployment/backend-3-tier-deployment   cpu: 1%/70%   3         10        3          20m

Le nombre de replicas lorsqu'on enlève les requêtes.