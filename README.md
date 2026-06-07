# Kubernetes RBAC Project

## Overview
This project demonstrates Kubernetes Role-Based Access Control (RBAC).

## Components
- ServiceAccount
- Role
- RoleBinding

## Features
- Read-only access to Pods
- Permission verification using kubectl auth can-i

## Verification
- Created ServiceAccount (dev-user)
- Created Role (pod-reader)
- Bound Role to ServiceAccount
- Verified pod listing permission
- Verified pod deletion is denied

## Technologies
- Kubernetes
- Minikube
- RBAC
