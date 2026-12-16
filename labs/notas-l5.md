# Ver juntos el Deployment, el pod, el Service y el Ingress
kubectl get deployment,pods,service,ingress

    deployment.apps/api   1/1     1            1           11m

    NAME                       READY   STATUS    RESTARTS   AGE
    pod/api-657749cb4d-m8v9x   1/1     Running   0          11m

    NAME          TYPE        CLUSTER-IP    EXTERNAL-IP   PORT(S)   AGE
    service/api   ClusterIP   10.0.70.165   <none>        80/TCP    11m

    NAME                            CLASS         HOSTS                                                   ADDRESS          PORTS   AGE
    ingress.networking.k8s.io/api   nginx-curso   curso-azure-api-7413.swedencentral.cloudapp.azure.com   57.174.165.145   80      11m

# Ver a qué IP de pod envía el tráfico el Service
kubectl get endpointslices -l kubernetes.io/service-name=api

    NAME        ADDRESSTYPE   PORTS   ENDPOINTS      AGE
    api-p7skx   IPv4          3000    10.244.1.158   13m
