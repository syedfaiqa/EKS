# Jenkins on AWS EKS

This repository contains Kubernetes YAML manifests to deploy Jenkins on an AWS EKS cluster.

## Components
- ServiceAccount and RBAC for Jenkins
- PersistentVolume and PersistentVolumeClaim using EBS
- Jenkins Deployment
- NodePort Service for Jenkins access

## Usage
Apply manifests in order:

kubectl apply -f svc-account.yaml  
kubectl apply -f pv.yaml  
kubectl apply -f pvc.yaml  
kubectl apply -f jenkins.yaml  

## Access Jenkins
Use the NodePort exposed on port 30080.
