# Kubernetes Runtime Threat Detection using eBPF

## 🚀 Overview
This project demonstrates advanced Kubernetes runtime security using eBPF and Cilium Tetragon. 
It captures real-time process execution and detects suspicious behavior at kernel level.

## 🛠️ Tech Stack
- Kubernetes (Minikube)
- Cilium Tetragon
- eBPF
- Linux
- kubectl

## 🧩 Architecture
- Kubernetes cluster running on Minikube
- Tetragon deployed as DaemonSet in kube-system namespace
- eBPF hooks attached to kernel syscalls
- Custom TracingPolicies for runtime detection

## 🔍 Tracing Policy
A TracingPolicy was applied to monitor:
- Process execution (execve)
- Shell access inside containers
- Process exit events

## ⚔️ Attack Simulation
Simulated container-level attacks using BusyBox:
```bash
cat /etc/passwd
/bin/bash# ebpf-kubernetes-runtime-security
Advanced Kubernetes runtime threat detection using eBPF and Cilium Tetragon with real-time attack simulation.
