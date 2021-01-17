- Kubernetes (k8s) docs: https://kubernetes.io/docs/home/
- Install: https://kubernetes.io/docs/tasks/tools/install-kubectl/
- Kubectl plugins (krew): https://krew.sigs.k8s.io/plugins/
- Helm (to install packages): https://helm.sh/
- Helm charts (artifact hub): https://artifacthub.io/
- Client side UI: https://k8slens.dev/ (or if you really want a cli https://github.com/derailed/k9s)
- Operators: https://operatorhub.io/
- Operator SDK (build your own operator): https://sdk.operatorframework.io/docs/overview/

Notes:
- Treat your clusters more like cattle than like pets, but don't stress it when you're starting
- Using a good UI makes you much more efficient, double click to exec into a pod is faster than kubectl-fu with aliases and you have nothing to prove
- Use helm through CI/CD pipelines, don't directly mess with your clusters
- The future of infrastructure management seems to be with kubernetes operators