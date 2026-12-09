| No. | Description | Command |
|-----|-------------|---------|
| 1 | Create Namespace | `kubectl create namespace <namespace>` |
| 2 | Get Namespaces | `kubectl get namespaces` |
| 3 | Describe Namespace | `kubectl describe namespace <namespace>` |
| 4 | Delete Namespace | `kubectl delete namespace <namespace>` |
| 5 | Apply Namespace YAML | `kubectl apply -f namespace.yaml` |
| 6 | Get Namespace YAML | `kubectl get namespace <namespace> -o yaml` |
| 7 | Create Pod | `kubectl run <pod-name> --image=<image-name> -n <namespace>` |
| 8 | Create Pod with Labels | `kubectl run <pod-name> --image=<image-name> --labels="app=nginx" -n <namespace>` |
| 9 | Get Pods | `kubectl get pods -n <namespace>` |
| 10 | Get Pods in All Namespaces | `kubectl get pods -A` |
| 11 | Get Pods with Node and IP Details | `kubectl get pods -n <namespace> -o wide` |
| 12 | Describe Pod | `kubectl describe pod <pod-name> -n <namespace>` |
| 13 | Delete Pod | `kubectl delete pod <pod-name> -n <namespace>` |
| 14 | Delete All Pods | `kubectl delete pods --all -n <namespace>` |
| 15 | Access Pod Shell | `kubectl exec -it <pod-name> -n <namespace> -- /bin/bash` |
| 16 | Access Pod Shell (Alpine/BusyBox) | `kubectl exec -it <pod-name> -n <namespace> -- /bin/sh` |
| 17 | View Pod Logs | `kubectl logs <pod-name> -n <namespace>` |
| 18 | Follow Pod Logs | `kubectl logs -f <pod-name> -n <namespace>` |
| 19 | Get Previous Container Logs | `kubectl logs <pod-name> --previous -n <namespace>` |
| 20 | Get Pod YAML | `kubectl get pod <pod-name> -n <namespace> -o yaml` |
| 21 | Get Pod Labels | `kubectl get pods -n <namespace> --show-labels` |
| 22 | Get Pods by Label | `kubectl get pods -n <namespace> -l app=nginx` |
| 23 | Watch Pod Status | `kubectl get pods -n <namespace> -w` |
| 24 | Apply Pod YAML | `kubectl apply -f pod.yaml` |
| 25 | Create Deployment | `kubectl create deployment <deployment-name> --image=<image-name> -n <namespace>` |
| 26 | Create Deployment with Replicas | `kubectl create deployment <deployment-name> --image=<image-name> --replicas=2 -n <namespace>` |
| 27 | Get Deployments | `kubectl get deployments -n <namespace>` |
| 28 | Get All Deployments | `kubectl get deployments -A` |
| 29 | Describe Deployment | `kubectl describe deployment <deployment-name> -n <namespace>` |
| 30 | Delete Deployment | `kubectl delete deployment <deployment-name> -n <namespace>` |
| 31 | Scale Deployment | `kubectl scale deployment/<deployment-name> --replicas=<replica-count> -n <namespace>` |
| 32 | Update Deployment Image | `kubectl set image deployment/<deployment-name> <container-name>=<image-name>:<tag> -n <namespace>` |
| 33 | Check Rollout Status | `kubectl rollout status deployment/<deployment-name> -n <namespace>` |
| 34 | View Rollout History | `kubectl rollout history deployment/<deployment-name> -n <namespace>` |
| 35 | Undo Deployment | `kubectl rollout undo deployment/<deployment-name> -n <namespace>` |
| 36 | Restart Deployment | `kubectl rollout restart deployment/<deployment-name> -n <namespace>` |
| 37 | Pause Deployment | `kubectl rollout pause deployment/<deployment-name> -n <namespace>` |
| 38 | Resume Deployment | `kubectl rollout resume deployment/<deployment-name> -n <namespace>` |
| 39 | Get Deployment YAML | `kubectl get deployment <deployment-name> -n <namespace> -o yaml` |
| 40 | Edit Deployment | `kubectl edit deployment <deployment-name> -n <namespace>` |
| 41 | Apply Deployment YAML | `kubectl apply -f deployment.yaml` |
| 42 | Create ReplicaSet using YAML | `kubectl apply -f replicaset.yaml` |
| 43 | Get ReplicaSets | `kubectl get replicaset -n <namespace>` |
| 44 | Get ReplicaSets (Short Form) | `kubectl get rs -n <namespace>` |
| 45 | Describe ReplicaSet | `kubectl describe rs <replicaset-name> -n <namespace>` |
| 46 | Delete ReplicaSet | `kubectl delete rs <replicaset-name> -n <namespace>` |
| 47 | Scale ReplicaSet | `kubectl scale rs/<replicaset-name> --replicas=<replica-count> -n <namespace>` |
| 48 | Get ReplicaSet YAML | `kubectl get rs <replicaset-name> -n <namespace> -o yaml` |
| 49 | Get ReplicaSet Labels | `kubectl get rs -n <namespace> --show-labels` |
| 50 | Edit ReplicaSet | `kubectl edit rs <replicaset-name> -n <namespace>` |
| 51 | Create DaemonSet using YAML | `kubectl apply -f daemonset.yaml` |
| 52 | Get DaemonSets | `kubectl get daemonsets -n <namespace>` |
| 53 | Get DaemonSets (Short Form) | `kubectl get ds -n <namespace>` |
| 54 | Describe DaemonSet | `kubectl describe ds <daemonset-name> -n <namespace>` |
| 55 | Delete DaemonSet | `kubectl delete ds <daemonset-name> -n <namespace>` |
| 56 | Get DaemonSet YAML | `kubectl get ds <daemonset-name> -n <namespace> -o yaml` |
| 57 | Edit DaemonSet | `kubectl edit ds <daemonset-name> -n <namespace>` |
| 58 | Update DaemonSet Image | `kubectl set image daemonset/<daemonset-name> <container-name>=<image-name>:<tag> -n <namespace>` |
| 59 | Check DaemonSet Rollout | `kubectl rollout status daemonset/<daemonset-name> -n <namespace>` |
| 60 | Restart DaemonSet | `kubectl rollout restart daemonset/<daemonset-name> -n <namespace>` |
| 61 | Undo DaemonSet | `kubectl rollout undo daemonset/<daemonset-name> -n <namespace>` |
| 62 | Add Label to Pod | `kubectl label pod <pod-name> app=nginx -n <namespace>` |
| 63 | Update Existing Label | `kubectl label pod <pod-name> app=apache --overwrite -n <namespace>` |
| 64 | Remove Label from Pod | `kubectl label pod <pod-name> app- -n <namespace>` |
| 65 | Get Pods by Label | `kubectl get pods -l app=nginx -n <namespace>` |
| 66 | Get All Resources with Labels | `kubectl get all -n <namespace> --show-labels` |
| 67 | Add Annotation to Pod | `kubectl annotate pod <pod-name> description="Nginx Pod" -n <namespace>` |
| 68 | Update Annotation | `kubectl annotate pod <pod-name> description="Updated Pod" --overwrite -n <namespace>` |
| 69 | Remove Annotation | `kubectl annotate pod <pod-name> description- -n <namespace>` |
| 70 | View Annotations | `kubectl describe pod <pod-name> -n <namespace>` |
| 71 | Get Pods with Multiple Labels (AND) | `kubectl get pods -l app=nginx,tier=frontend -n <namespace>` |
| 72 | Get Pods Where Label Exists | `kubectl get pods -l app -n <namespace>` |
| 73 | Get Pods Where Label Does Not Exist | `kubectl get pods -l '!app' -n <namespace>` |
| 74 | Get Pods with Set-Based Selector | `kubectl get pods -l 'environment in (production,staging)' -n <namespace>` |
| 75 | Get Pods Where Label Does Not Equal | `kubectl get pods -l 'environment!=dev' -n <namespace>` |
| 76 | Create ClusterIP Service | `kubectl expose deployment <deployment-name> --port=80 --target-port=80 -n <namespace>` |
| 77 | Create NodePort Service | `kubectl expose deployment <deployment-name> --type=NodePort --port=80 -n <namespace>` |
| 78 | Get Services | `kubectl get services -n <namespace>` |
| 79 | Get Services (Short Form) | `kubectl get svc -n <namespace>` |
| 80 | Describe Service | `kubectl describe svc <service-name> -n <namespace>` |
| 81 | Delete Service | `kubectl delete svc <service-name> -n <namespace>` |
| 82 | Get Service YAML | `kubectl get svc <service-name> -n <namespace> -o yaml` |
| 83 | Apply Service YAML | `kubectl apply -f service.yaml` |
| 84 | Get Endpoints | `kubectl get endpoints -n <namespace>` |
| 85 | Get EndpointSlices | `kubectl get endpointslices -n <namespace>` |
| 86 | Create ConfigMap | `kubectl create configmap <configmap-name> --from-literal=APP_ENV=production -n <namespace>` |
| 87 | Create ConfigMap from File | `kubectl create configmap <configmap-name> --from-file=<file-path> -n <namespace>` |
| 88 | Get ConfigMaps | `kubectl get configmaps -n <namespace>` |
| 89 | Describe ConfigMap | `kubectl describe configmap <configmap-name> -n <namespace>` |
| 90 | Delete ConfigMap | `kubectl delete configmap <configmap-name> -n <namespace>` |
| 91 | Get ConfigMap YAML | `kubectl get configmap <configmap-name> -n <namespace> -o yaml` |
| 92 | Apply ConfigMap YAML | `kubectl apply -f configmap.yaml` |
| 93 | Create Secret | `kubectl create secret generic <secret-name> --from-literal=username=admin -n <namespace>` |
| 94 | Get Secrets | `kubectl get secrets -n <namespace>` |
| 95 | Describe Secret | `kubectl describe secret <secret-name> -n <namespace>` |
| 96 | Delete Secret | `kubectl delete secret <secret-name> -n <namespace>` |
| 97 | Get Secret YAML | `kubectl get secret <secret-name> -n <namespace> -o yaml` |
| 98 | Apply Secret YAML | `kubectl apply -f secret.yaml` |
| 99 | Create Resource from YAML | `kubectl apply -f <yaml_file>` |
| 100 | Apply All YAML Files in Directory | `kubectl apply -f <directory>/` |
| 101 | Apply Multiple YAML Files | `kubectl apply -f pod.yaml -f deployment.yaml` |
| 102 | Delete Resource using YAML | `kubectl delete -f <yaml_file>` |
| 103 | Delete All Resources from Directory | `kubectl delete -f <directory>/` |
| 104 | Create Resource (Without Applying) | `kubectl create -f <yaml_file>` |
| 105 | Validate YAML / Preview Changes | `kubectl apply --dry-run=client -f <yaml_file>` |
| 106 | Preview Changes Before Applying | `kubectl diff -f <yaml_file>` |
| 107 | Explain Kubernetes Resource | `kubectl explain pod` |
| 108 | Explain Pod Specification | `kubectl explain pod.spec` |
| 109 | Explain Deployment Specification | `kubectl explain deployment.spec` |
| 110 | Get Cluster Information | `kubectl cluster-info` |
| 111 | Get Nodes | `kubectl get nodes` |
| 112 | Get Nodes with Details | `kubectl get nodes -o wide` |
| 113 | Describe Node | `kubectl describe node <node-name>` |
| 114 | Get Node YAML | `kubectl get node <node-name> -o yaml` |
| 115 | Get Cluster Components | `kubectl get componentstatuses` |
| 116 | View API Resources | `kubectl api-resources` |
| 117 | View API Versions | `kubectl api-versions` |
| 118 | View Current Context | `kubectl config current-context` |
| 119 | View All Contexts | `kubectl config get-contexts` |
| 120 | Switch Context | `kubectl config use-context <context-name>` |
| 121 | Get All Resources | `kubectl get all -n <namespace>` |
| 122 | Get Events | `kubectl get events -n <namespace>` |
| 123 | Get Events Sorted by Time | `kubectl get events -n <namespace> --sort-by='.metadata.creationTimestamp'` |
| 124 | Check Node Resource Usage | `kubectl top nodes` |
| 125 | Check Pod Resource Usage | `kubectl top pods -n <namespace>` |
| 126 | Check Pod Resource Usage in All Namespaces | `kubectl top pods -A` |
| 127 | Watch All Resources | `kubectl get all -n <namespace> -w` |
| 128 | Delete Deployment and Its Managed Pods | `kubectl delete deployment <deployment-name> -n <namespace>` |
| 129 | Edit Resource | `kubectl edit <resource-type> <resource-name> -n <namespace>` |
| 130 | Get Resource in JSON Format | `kubectl get pod <pod-name> -n <namespace> -o json` |
| 131 | Copy File from Local to Pod | `kubectl cp <local-file> <namespace>/<pod-name>:<container-path>` |
| 132 | Copy File from Pod to Local | `kubectl cp <namespace>/<pod-name>:<container-path> <local-file>` |
| 133 | Create ConfigMap (Quick) | `kubectl create configmap <configmap-name> --from-literal=key=value -n <namespace>` |
| 134 | Create Secret (Quick) | `kubectl create secret generic <secret-name> --from-literal=key=value -n <namespace>` |
| 135 | Expose Deployment | `kubectl expose deployment <deployment-name> --port=80 -n <namespace>` |
| 136 | Scale Deployment (Quick) | `kubectl scale deployment <deployment-name> --replicas=3 -n <namespace>` |
| 137 | Generate Pod YAML without Creating | `kubectl run <pod-name> --image=<image-name> --dry-run=client -o yaml` |
| 138 | Generate Deployment YAML without Creating | `kubectl create deployment <deployment-name> --image=<image-name> --dry-run=client -o yaml` |
| 139 | Pods Shortcut | `kubectl get po -n <namespace>` |
| 140 | Deployments Shortcut | `kubectl get deploy -n <namespace>` |
| 141 | Namespaces Shortcut | `kubectl get ns` |
| 142 | Persistent Volume Claims Shortcut | `kubectl get pvc -n <namespace>` |
| 143 | Persistent Volumes | `kubectl get pv` |
| 144 | Storage Classes | `kubectl get sc` |
| 145 | Create Job | `kubectl apply -f job.yaml` |
| 146 | Get Jobs | `kubectl get jobs -n <namespace>` |
| 147 | Describe Job | `kubectl describe job <job-name> -n <namespace>` |
| 148 | View Job Logs | `kubectl logs job/<job-name> -n <namespace>` |
| 149 | Delete Job | `kubectl delete job <job-name> -n <namespace>` |
| 150 | Get Job YAML | `kubectl get job <job-name> -n <namespace> -o yaml` |
| 151 | Watch Jobs | `kubectl get jobs -n <namespace> -w` |
| 152 | Create Job Imperatively | `kubectl create job <job-name> --image=busybox -- sh -c "echo Hello Kubernetes"` |
| 153 | Suspend Job | `kubectl patch job <job-name> -n <namespace> -p '{"spec":{"suspend":true}}'` |
| 154 | Resume Job | `kubectl patch job <job-name> -n <namespace> -p '{"spec":{"suspend":false}}'` |
| 155 | Create CronJob | `kubectl apply -f cronjob.yaml` |
| 156 | Get CronJobs | `kubectl get cronjobs -n <namespace>` |
| 157 | Get CronJobs (Short Form) | `kubectl get cj -n <namespace>` |
| 158 | Describe CronJob | `kubectl describe cronjob <cronjob-name> -n <namespace>` |
| 159 | Delete CronJob | `kubectl delete cronjob <cronjob-name> -n <namespace>` |
| 160 | Get CronJob YAML | `kubectl get cronjob <cronjob-name> -n <namespace> -o yaml` |
| 161 | Suspend CronJob | `kubectl patch cronjob <cronjob-name> -n <namespace> -p '{"spec":{"suspend":true}}'` |
| 162 | Resume CronJob | `kubectl patch cronjob <cronjob-name> -n <namespace> -p '{"spec":{"suspend":false}}'` |
| 163 | Manually Trigger CronJob | `kubectl create job manual-job --from=cronjob/<cronjob-name> -n <namespace>` |
| 164 | Watch CronJob | `kubectl get cronjobs -n <namespace> -w` |