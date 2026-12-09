# Create Namespace
kubectl create namespace <namespace>

# Get Namespaces
kubectl get namespaces

# Describe Namespace
kubectl describe namespace <namespace>

# Delete Namespace
kubectl delete namespace <namespace>

# Apply Namespace YAML
kubectl apply -f namespace.yaml

# Get Namespace YAML
kubectl get namespace <namespace> -o yaml

# Create Pod
kubectl run <pod-name> --image=<image-name> -n <namespace>

# Create Pod with Labels
kubectl run <pod-name> --image=<image-name> --labels="app=nginx" -n <namespace>

# Get Pods
kubectl get pods -n <namespace>

# Get Pods in All Namespaces
kubectl get pods -A

# Get Pods with Node and IP Details
kubectl get pods -n <namespace> -o wide

# Describe Pod
kubectl describe pod <pod-name> -n <namespace>

# Delete Pod
kubectl delete pod <pod-name> -n <namespace>

# Delete All Pods
kubectl delete pods --all -n <namespace>

# Access Pod Shell
kubectl exec -it <pod-name> -n <namespace> -- /bin/bash

# Access Pod Shell (Alpine/BusyBox)
kubectl exec -it <pod-name> -n <namespace> -- /bin/sh

# View Pod Logs
kubectl logs <pod-name> -n <namespace>

# Follow Pod Logs
kubectl logs -f <pod-name> -n <namespace>

# Get Previous Container Logs
kubectl logs <pod-name> --previous -n <namespace>

# Get Pod YAML
kubectl get pod <pod-name> -n <namespace> -o yaml

# Get Pod Labels
kubectl get pods -n <namespace> --show-labels

# Get Pods by Label
kubectl get pods -n <namespace> -l app=nginx

# Watch Pod Status
kubectl get pods -n <namespace> -w

# Apply Pod YAML
kubectl apply -f pod.yaml

# Create Deployment
kubectl create deployment <deployment-name> --image=<image-name> -n <namespace>

# Create Deployment with Replicas
kubectl create deployment <deployment-name> --image=<image-name> --replicas=2 -n <namespace>

# Get Deployments
kubectl get deployments -n <namespace>

# Get All Deployments
kubectl get deployments -A

# Describe Deployment
kubectl describe deployment <deployment-name> -n <namespace>

# Delete Deployment
kubectl delete deployment <deployment-name> -n <namespace>

# Scale Deployment
kubectl scale deployment/<deployment-name> --replicas=<replica-count> -n <namespace>

# Update Deployment Image
kubectl set image deployment/<deployment-name> <container-name>=<image-name>:<tag> -n <namespace>

# Check Rollout Status
kubectl rollout status deployment/<deployment-name> -n <namespace>

# View Rollout History
kubectl rollout history deployment/<deployment-name> -n <namespace>

# Undo Deployment
kubectl rollout undo deployment/<deployment-name> -n <namespace>

# Restart Deployment
kubectl rollout restart deployment/<deployment-name> -n <namespace>

# Pause Deployment
kubectl rollout pause deployment/<deployment-name> -n <namespace>

# Resume Deployment
kubectl rollout resume deployment/<deployment-name> -n <namespace>

# Get Deployment YAML
kubectl get deployment <deployment-name> -n <namespace> -o yaml

# Edit Deployment
kubectl edit deployment <deployment-name> -n <namespace>

# Apply Deployment YAML
kubectl apply -f deployment.yaml

# Create ReplicaSet using YAML
kubectl apply -f replicaset.yaml

# Get ReplicaSets
kubectl get replicaset -n <namespace>

# Get ReplicaSets (Short Form)
kubectl get rs -n <namespace>

# Describe ReplicaSet
kubectl describe rs <replicaset-name> -n <namespace>

# Delete ReplicaSet
kubectl delete rs <replicaset-name> -n <namespace>

# Scale ReplicaSet
kubectl scale rs/<replicaset-name> --replicas=<replica-count> -n <namespace>

# Get ReplicaSet YAML
kubectl get rs <replicaset-name> -n <namespace> -o yaml

# Get ReplicaSet Labels
kubectl get rs -n <namespace> --show-labels

# Edit ReplicaSet
kubectl edit rs <replicaset-name> -n <namespace>

# Create DaemonSet using YAML
kubectl apply -f daemonset.yaml

# Get DaemonSets
kubectl get daemonsets -n <namespace>

# Get DaemonSets (Short Form)
kubectl get ds -n <namespace>

# Describe DaemonSet
kubectl describe ds <daemonset-name> -n <namespace>

# Delete DaemonSet
kubectl delete ds <daemonset-name> -n <namespace>

# Get DaemonSet YAML
kubectl get ds <daemonset-name> -n <namespace> -o yaml

# Edit DaemonSet
kubectl edit ds <daemonset-name> -n <namespace>

# Update DaemonSet Image
kubectl set image daemonset/<daemonset-name> <container-name>=<image-name>:<tag> -n <namespace>

# Check DaemonSet Rollout
kubectl rollout status daemonset/<daemonset-name> -n <namespace>

# Restart DaemonSet
kubectl rollout restart daemonset/<daemonset-name> -n <namespace>

# Undo DaemonSet
kubectl rollout undo daemonset/<daemonset-name> -n <namespace>

# Get Pods with Labels
kubectl get pods -n <namespace> --show-labels

# Add Label to Pod
kubectl label pod <pod-name> app=nginx -n <namespace>

# Update Existing Label
kubectl label pod <pod-name> app=apache --overwrite -n <namespace>

# Remove Label from Pod
kubectl label pod <pod-name> app- -n <namespace>

# Get Pods by Label
kubectl get pods -l app=nginx -n <namespace>

# Get All Resources with Labels
kubectl get all -n <namespace> --show-labels

# Add Annotation to Pod
kubectl annotate pod <pod-name> description="Nginx Pod" -n <namespace>

# Update Annotation
kubectl annotate pod <pod-name> description="Updated Pod" --overwrite -n <namespace>

# Remove Annotation
kubectl annotate pod <pod-name> description- -n <namespace>

# View Annotations
kubectl describe pod <pod-name> -n <namespace>

# Get Annotations in YAML
kubectl get pod <pod-name> -n <namespace> -o yaml

# Get Pods by Exact Label
kubectl get pods -l app=nginx -n <namespace>

# Get Pods with Multiple Labels (AND)
kubectl get pods -l app=nginx,tier=frontend -n <namespace>

# Get Pods Where Label Exists
kubectl get pods -l app -n <namespace>

# Get Pods Where Label Does Not Exist
kubectl get pods -l '!app' -n <namespace>

# Get Pods with Set-Based Selector
kubectl get pods -l 'environment in (production,staging)' -n <namespace>

# Get Pods Where Label Does Not Equal
kubectl get pods -l 'environment!=dev' -n <namespace>

# Create ClusterIP Service
kubectl expose deployment <deployment-name> --port=80 --target-port=80 -n <namespace>

# Create NodePort Service
kubectl expose deployment <deployment-name> --type=NodePort --port=80 -n <namespace>

# Get Services
kubectl get services -n <namespace>

# Get Services (Short Form)
kubectl get svc -n <namespace>

# Describe Service
kubectl describe svc <service-name> -n <namespace>

# Delete Service
kubectl delete svc <service-name> -n <namespace>

# Get Service YAML
kubectl get svc <service-name> -n <namespace> -o yaml

# Apply Service YAML
kubectl apply -f service.yaml

# Get Endpoints
kubectl get endpoints -n <namespace>

# Get EndpointSlices
kubectl get endpointslices -n <namespace>

# Create ConfigMap
kubectl create configmap <configmap-name> --from-literal=APP_ENV=production -n <namespace>

# Create ConfigMap from File
kubectl create configmap <configmap-name> --from-file=<file-path> -n <namespace>

# Get ConfigMaps
kubectl get configmaps -n <namespace>

# Describe ConfigMap
kubectl describe configmap <configmap-name> -n <namespace>

# Delete ConfigMap
kubectl delete configmap <configmap-name> -n <namespace>

# Get ConfigMap YAML
kubectl get configmap <configmap-name> -n <namespace> -o yaml

# Apply ConfigMap YAML
kubectl apply -f configmap.yaml

# Create Secret
kubectl create secret generic <secret-name> --from-literal=username=admin -n <namespace>

# Get Secrets
kubectl get secrets -n <namespace>

# Describe Secret
kubectl describe secret <secret-name> -n <namespace>

# Delete Secret
kubectl delete secret <secret-name> -n <namespace>

# Get Secret YAML
kubectl get secret <secret-name> -n <namespace> -o yaml

# Apply Secret YAML
kubectl apply -f secret.yaml

# Create Resource from YAML
kubectl apply -f <yaml_file>

# Apply All YAML Files in Directory
kubectl apply -f <directory>/

# Apply Multiple YAML Files
kubectl apply -f pod.yaml -f deployment.yaml

# Delete Resource using YAML
kubectl delete -f <yaml_file>

# Delete All Resources from Directory
kubectl delete -f <directory>/

# Create Resource (Without Applying)
kubectl create -f <yaml_file>

# Validate YAML / Preview Changes
kubectl apply --dry-run=client -f <yaml_file>

# Preview Changes Before Applying
kubectl diff -f <yaml_file>

# Explain Kubernetes Resource
kubectl explain pod

# Explain Pod Specification
kubectl explain pod.spec

# Explain Deployment Specification
kubectl explain deployment.spec

# Get Cluster Information
kubectl cluster-info

# Get Nodes
kubectl get nodes

# Get Nodes with Details
kubectl get nodes -o wide

# Describe Node
kubectl describe node <node-name>

# Get Node YAML
kubectl get node <node-name> -o yaml

# Get Cluster Components
kubectl get componentstatuses

# View API Resources
kubectl api-resources

# View API Versions
kubectl api-versions

# View Current Context
kubectl config current-context

# View All Contexts
kubectl config get-contexts

# Switch Context
kubectl config use-context <context-name>

# Get All Resources
kubectl get all -n <namespace>

# Get Events
kubectl get events -n <namespace>

# Get Events Sorted by Time
kubectl get events -n <namespace> --sort-by='.metadata.creationTimestamp'

# Describe Pod
kubectl describe pod <pod-name> -n <namespace>

# View Pod Logs
kubectl logs <pod-name> -n <namespace>

# View Previous Container Logs
kubectl logs <pod-name> --previous -n <namespace>

# Check Resource Usage
kubectl top nodes

# Check Pod Resource Usage
kubectl top pods -n <namespace>

# Check Pod Resource Usage in All Namespaces
kubectl top pods -A

# Get Pod Status
kubectl get pods -n <namespace> -o wide

# Watch All Resources
kubectl get all -n <namespace> -w

# Get All Resources in Namespace
kubectl get all -n <namespace>

# Delete All Resources of a Type
kubectl delete pods --all -n <namespace>

# Delete Deployment and Its Managed Pods
kubectl delete deployment <deployment-name> -n <namespace>

# Delete All Resources Defined in a File
kubectl delete -f <yaml_file>

# Edit Resource
kubectl edit <resource-type> <resource-name> -n <namespace>

# Get Resource in JSON Format
kubectl get pod <pod-name> -n <namespace> -o json

# Get Resource in YAML Format
kubectl get pod <pod-name> -n <namespace> -o yaml

# Copy File from Local to Pod
kubectl cp <local-file> <namespace>/<pod-name>:<container-path>

# Copy File from Pod to Local
kubectl cp <namespace>/<pod-name>:<container-path> <local-file>

# Create Pod
kubectl run <pod-name> --image=<image-name> -n <namespace>

# Create Deployment
kubectl create deployment <deployment-name> --image=<image-name> -n <namespace>

# Create Namespace
kubectl create namespace <namespace>

# Create ConfigMap
kubectl create configmap <configmap-name> --from-literal=key=value -n <namespace>

# Create Secret
kubectl create secret generic <secret-name> --from-literal=key=value -n <namespace>

# Expose Deployment
kubectl expose deployment <deployment-name> --port=80 -n <namespace>

# Scale Deployment
kubectl scale deployment <deployment-name> --replicas=3 -n <namespace>

# Generate Pod YAML without Creating
kubectl run <pod-name> --image=<image-name> --dry-run=client -o yaml

# Generate Deployment YAML without Creating
kubectl create deployment <deployment-name> --image=<image-name> --dry-run=client -o yaml

# Get Everything
kubectl get all -n <namespace>

# Pods Shortcut
kubectl get po -n <namespace>

# Deployments Shortcut
kubectl get deploy -n <namespace>

# ReplicaSets Shortcut
kubectl get rs -n <namespace>

# DaemonSets Shortcut
kubectl get ds -n <namespace>

# Services Shortcut
kubectl get svc -n <namespace>

# Namespaces Shortcut
kubectl get ns

# Persistent Volume Claims Shortcut
kubectl get pvc -n <namespace>

# Persistent Volumes
kubectl get pv

# Storage Classes
kubectl get sc

# Create Job
kubectl apply -f job.yaml

# Get Jobs
kubectl get jobs -n <namespace>

# Describe Job
kubectl describe job <job-name> -n <namespace>

# Get Job Pods
kubectl get pods -n <namespace>

# View Job Logs
kubectl logs job/<job-name> -n <namespace>

# Delete Job
kubectl delete job <job-name> -n <namespace>

# Get Job YAML
kubectl get job <job-name> -n <namespace> -o yaml

# Watch Jobs
kubectl get jobs -n <namespace> -w

# Create Job Imperatively
kubectl create job <job-name> --image=busybox -- sh -c "echo Hello Kubernetes"

# Suspend Job
kubectl patch job <job-name> -n <namespace> -p '{"spec":{"suspend":true}}'

# Resume Job
kubectl patch job <job-name> -n <namespace> -p '{"spec":{"suspend":false}}'

# Create CronJob
kubectl apply -f cronjob.yaml

# Get CronJobs
kubectl get cronjobs -n <namespace>

# Short Form
kubectl get cj -n <namespace>

# Describe CronJob
kubectl describe cronjob <cronjob-name> -n <namespace>

# Delete CronJob
kubectl delete cronjob <cronjob-name> -n <namespace>

# Get CronJob YAML
kubectl get cronjob <cronjob-name> -n <namespace> -o yaml

# View Jobs Created by CronJob
kubectl get jobs -n <namespace>

# Suspend CronJob
kubectl patch cronjob <cronjob-name> -n <namespace> -p '{"spec":{"suspend":true}}'

# Resume CronJob
kubectl patch cronjob <cronjob-name> -n <namespace> -p '{"spec":{"suspend":false}}'

# Manually Trigger CronJob
kubectl create job manual-job --from=cronjob/<cronjob-name> -n <namespace>

# Watch CronJob
kubectl get cronjobs -n <namespace> -w

# View CronJob Logs
kubectl logs job/<job-name> -n <namespace>