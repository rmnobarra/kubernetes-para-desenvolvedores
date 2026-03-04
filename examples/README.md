# 📁 Manifestos YAML do Curso

Este diretório contém todos os manifestos Kubernetes usados ao longo do curso "Kubernetes na Prática".

## 🗂️ Organização por Módulo

### MÓDULO 0 — Fundação

| Arquivo | Descrição | Aula |
|---------|-----------|------|
| `kind-gateway.yaml` | Configuração kind multi-node (1 control-plane + 2 workers) | 01, 07 |
| `kind-config.yaml` | Configuração kind com port mapping (referência) | 01 |
| `01-simple-nginx-pod.yaml` | Pod simples nginx — ponto de partida | 02 |

### MÓDULO 1 — Workloads

| Arquivo | Descrição | Aula |
|---------|-----------|------|
| `02-nginx-deployment.yaml` | Deployment com 3 réplicas | 03 |
| `03-nginx-deployment-rolling.yaml` | RollingUpdate com maxSurge/maxUnavailable | 04 |
| `nginx-com-probes.yaml` | Health checks completos (liveness + readiness) | 05 |

### MÓDULO 2 — Networking

| Arquivo | Descrição | Aula |
|---------|-----------|------|
| `04-nginx-service.yaml` | Service ClusterIP | 06 |
| `05-nginx-service-nodeport.yaml` | Service NodePort (porta 30080) | 06 |
| `08-nginx-gateway-api.yaml` | Gateway + HTTPRoute com nip.io | 07 |
| `http-route.yaml` | HTTPRoute standalone (referência com IP fixo) | 07 |

### MÓDULO 3 — Configuração

| Arquivo | Descrição | Aula |
|---------|-----------|------|
| `06-nginx-configmap.yaml` | ConfigMap com nginx.conf e index.html | 08 |
| `07-nginx-deployment-configmap.yaml` | Deployment montando ConfigMap via volume | 08 |
| `configmap-envvars.yaml` | ConfigMap consumido via variáveis de ambiente | 08 |
| `10-nginx-secrets.yaml` | Secret Opaque com credenciais | 09 |
| `11-nginx-deployment-secrets.yaml` | Deployment consumindo Secrets (env + volume) | 09 |
| `nginx-com-secrets.yaml` | Secret + Deployment all-in-one (alternativa) | 09 |
| `12-nginx-resources.yaml` | Namespace + ResourceQuota + LimitRange + Deployment | 10 |

### MÓDULO 4 — Escalabilidade

| Arquivo | Descrição | Aula |
|---------|-----------|------|
| `09-nginx-hpa.yaml` | HorizontalPodAutoscaler (CPU-based) | 11 |
| `k6-nginx-load.yaml` | Teste de carga com k6 (50 VUs × 120s) | 11 |

### MÓDULO 5 — Troubleshooting

| Arquivo | Descrição | Aula |
|---------|-----------|------|
| `nginx-sem-config.yaml` | Pod com CreateContainerConfigError | 12 |
| `tshoot01.yaml` | Pod com CrashLoopBackOff | 12 |

---

## 🧵 Fio Condutor: Evolução do nginx-alpine

Os arquivos seguem uma progressão lógica, cada um evoluindo o anterior:

```
01-simple-nginx-pod.yaml
    ↓ (adiciona Deployment + réplicas)
02-nginx-deployment.yaml
    ↓ (adiciona RollingUpdate strategy)
03-nginx-deployment-rolling.yaml
    ↓ (adiciona health checks)
nginx-com-probes.yaml
    ↓ (adiciona Service)
04-nginx-service.yaml
    ↓ (adiciona ConfigMap)
06-nginx-configmap.yaml + 07-nginx-deployment-configmap.yaml
    ↓ (adiciona HPA)
09-nginx-hpa.yaml
```

---

## 🚀 Uso Rápido

```bash
# Aplicar um manifesto específico
kubectl apply -f 02-nginx-deployment.yaml

# Aplicar todos os manifestos de uma vez (não recomendado para aprendizado!)
kubectl apply -f .

# Deletar recursos de um manifesto
kubectl delete -f 02-nginx-deployment.yaml

# Ver o diff antes de aplicar
kubectl diff -f 02-nginx-deployment.yaml
```

---

## 📝 Notas

- Todos os manifestos usam `nginx:1.28-alpine` para consistência
- Arquivos numerados (01-12) seguem a ordem das aulas
- Arquivos sem número são variações ou referências adicionais
- Sempre leia os comentários inline nos YAMLs — eles explicam cada campo
