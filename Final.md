Let's login to Kubernetes Cluster.

```bash
gcloud auth login
gcloud container clusters get-credentials gke --region europe-west6

Fetching cluster endpoint and auth data.
kubeconfig entry generated for gke.

kubectl get pods --all-namespaces 


NAMESPACE     NAME                                                        READY   STATUS    RESTARTS   AGE
kube-system   event-exporter-gke-6c56555957-fddln                         2/2     Running   0          53m
kube-system   fluentd-gke-7kgw4                                           2/2     Running   0          49m
kube-system   fluentd-gke-scaler-cd4d654d7-754v6                          1/1     Running   0          53m
kube-system   fluentd-gke-tn9bc                                           2/2     Running   3          49m
kube-system   fluentd-gke-vtwt5                                           2/2     Running   1          49m
kube-system   gke-metrics-agent-849q5                                     1/1     Running   0          49m
kube-system   gke-metrics-agent-dzc9d                                     1/1     Running   0          49m
kube-system   gke-metrics-agent-kxtz4                                     1/1     Running   0          49m
kube-system   kube-dns-5c9ff9fc54-mhx82                                   4/4     Running   0          53m
kube-system   kube-dns-5c9ff9fc54-nk8n8                                   4/4     Running   0          49m
kube-system   kube-dns-autoscaler-645f7d66cf-cvlrb                        1/1     Running   0          53m
kube-system   kube-proxy-gke-gke-gke-node-pool-0228a416-n852              1/1     Running   0          49m
kube-system   kube-proxy-gke-gke-gke-node-pool-730284fe-hzkt              1/1     Running   0          49m
kube-system   kube-proxy-gke-gke-gke-node-pool-e3d1fe15-3dpg              1/1     Running   0          49m
kube-system   l7-default-backend-678889f899-2np57                         1/1     Running   0          53m
kube-system   metrics-server-v0.3.6-7b7d6c7576-6v947                      2/2     Running   0          53m
kube-system   prometheus-to-sd-fl7kl                                      1/1     Running   0          49m
kube-system   prometheus-to-sd-gzl6x                                      1/1     Running   0          49m
kube-system   prometheus-to-sd-xp4m4                                      1/1     Running   0          49m
kube-system   stackdriver-metadata-agent-cluster-level-79f667d5c9-7cnjs   2/2     Running   0          48m

kubectl get nodes                                                                                                                                     

NAME                                  STATUS   ROLES    AGE   VERSION
gke-gke-gke-node-pool-0228a416-n852   Ready    <none>   49m   v1.16.9-gke.2
gke-gke-gke-node-pool-730284fe-hzkt   Ready    <none>   49m   v1.16.9-gke.2
gke-gke-gke-node-pool-e3d1fe15-3dpg   Ready    <none>   49m   v1.16.9-gke.2
```

🎉 Finally, **GKE Cluster** is ready.