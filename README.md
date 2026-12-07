# GitOps Pipeline Repository

This repository contains modular GitOps pipelines and infrastructure components for deploying containerized workloads across Azure Kubernetes Service (AKS) and AWS EC2 environments.

## Table of Contents

- [1. Dockerfile for Mario Project in GitOps Repo](#1-dockerfile-for-mario-project-in-gitops-repo)
- [2. Build and Push Mario Docker Image to DockerHub GitOps Repo](#2-build-and-push-mario-docker-image-to-dockerhub-gitops-repo)
- [3. Dynamic Tag While Building and Pushing Mario Docker Image to DockerHub GitOps Pipeline](#3-dynamic-tag-while-building-and-pushing-mario-docker-image-to-dockerhub-gitops-pipeline)
- [4. Container Scanning for Mario Docker Image GitOps Pipeline Repo](#4-container-scanning-for-mario-docker-image-gitops-pipeline-repo)
- [5. Deploy Mario Docker Image on Azure K8s Using ArgoCD GitOps Repo](#5-deploy-mario-docker-image-on-azure-k8s-using-argocd-gitops-repo)
- [6. End to End GitOps Repo for Mario Using Terraform](#6-end-to-end-gitops-repo-for-mario-using-terraform)
- [7. GitOps AKS ArgoCD Terraform Repo](#7-gitops-aks-argocd-terraform-repo)
- [8. GitOps AKS Terraform Infra Repo](#8-gitops-aks-terraform-infra-repo)
- [9. GitOps AWS EC2 Terraform Repo](#9-gitops-aws-ec2-terraform-repo)
- [10. GitOps Integrate SonarQube for Code Analysis Repo](#10-gitops-integrate-sonarqube-for-code-analysis-repo)
- [11. GitOps Integrate SonarQube Quality Gates for Code Analysis Repo](#11-gitops-integrate-sonarqube-quality-gates-for-code-analysis-repo)
- [12. GitOps Pipeline SuperMario Repo](#12-gitops-pipeline-supermario-repo)
- [13. Code Changes for Game Controls S Key to Start Game](#13-code-changes-for-game-controls-s-key-to-start-game)

---

## 1. [Dockerfile for Mario Project in GitOps Repo](./dockerfile-for-mario-project-in-gitops-repo)

Contains the Dockerfile configuration for containerizing the Super Mario project as part of the GitOps workflow.

## 2. [Build and Push Mario Docker Image to DockerHub GitOps Repo](./build-push-mario-docker-image-dockerhub-gitops-repo)

Pipeline steps for building the Mario Docker image and pushing it to DockerHub as part of the GitOps repository.

## 3. [Dynamic Tag While Building and Pushing Mario Docker Image to DockerHub GitOps Pipeline](./dynamic-tag-while-building-pushing-mario-docker-image-to-dockerhub-gitops-pipeline)

Implements dynamic tagging strategy during the build and push process for Mario Docker images to DockerHub.

## 4. [Container Scanning for Mario Docker Image GitOps Pipeline Repo](./container-scanning-for-mario-docker-image-gitops-pipeline-repo)

Container image security scanning workflows integrated into the Mario GitOps pipeline for vulnerability detection.

## 5. [Deploy Mario Docker Image on Azure K8s Using ArgoCD GitOps Repo](./deploy-mario-docker-image-on-azure-k8s-using-argocd-gitops-repo)

ArgoCD-based GitOps deployment configuration for deploying Mario container images on Azure Kubernetes Service (AKS).

## 6. [End to End GitOps Repo for Mario Using Terraform](./end-to-end-gitops-repo-for-mario-using-terraform)

End-to-end infrastructure provisioning and application deployment using Terraform as part of the Mario GitOps workflow.

## 7. [GitOps AKS ArgoCD Terraform Repo](./gitops-aks-argocd-terraform-repo)

Terraform-based infrastructure for AKS cluster provisioning with ArgoCD GitOps integration.

## 8. [GitOps AKS Terraform Infra Repo](./gitops-aks-terraform-infra-repo)

Infrastructure-as-Code Terraform modules for provisioning Azure Kubernetes Service (AKS) clusters.

## 9. [GitOps AWS EC2 Terraform Repo](./gitops-aws-ec2-terraform-repo)

Terraform configuration for provisioning AWS EC2 instances as part of the GitOps infrastructure pipeline.

## 10. [GitOps Integrate SonarQube for Code Analysis Repo](./gitops-integrate-sonarqube-for-code-analysis-repo)

SonarQube integration into the GitOps pipeline for static code analysis and quality reporting.

## 11. [GitOps Integrate SonarQube Quality Gates for Code Analysis Repo](./gitops-integrate-sonarqube-quality-gates-for-code-analysis-repo)

SonarQube quality gates enforcement within the GitOps pipeline to ensure code quality standards.

## 12. [GitOps Pipeline SuperMario Repo](./gitops-pipeline-supermario-repo)

Core GitOps pipeline repository for the SuperMario application, orchestrating build, scan, and deploy stages.

## 13. [Code Changes for Game Controls S Key to Start Game](./code-changes-for-game-controls-S-key-to-start-game)

Application code changes specific to game controls, including mapping the S key to start the game.

---

## Overview

This repository follows a modular GitOps structure where each folder represents an independent pipeline stage or infrastructure component. The typical end-to-end flow is:

1. **Build** → Dockerfile creation & image build
2. **Push** → Push to DockerHub with dynamic tagging
3. **Scan** → Container vulnerability scanning
4. **Deploy** → ArgoCD deployment to AKS
5. **Infra** → Terraform provisioning (AKS, AWS EC2)
6. **Quality** → SonarQube analysis and quality gates
7. **Pipeline** → SuperMario end-to-end orchestration

Each subfolder contains its own `README.md`, configuration files, and pipeline definitions specific to that stage.