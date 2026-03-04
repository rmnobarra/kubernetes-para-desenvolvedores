# Curso: Kubernetes para desenvolvedores

---

## EMENTA DO CURSO

### 📋 Informações Gerais

| Item | Detalhe |
|------|---------|
| **Nome** | Kubernetes para desenvolvedores |
| **Nível** | Intermediário (pressupõe conhecimento básico de containers/Docker) |
| **Formato** | Videoaulas gravadas + exercícios práticos |
| **Duração estimada** | ~15 horas (15 aulas de ~60 min) |
| **Ambiente** | kind (local) ou qualquer cluster K8s |
| **Pré-requisitos** | Docker básico, linha de comando Linux |

### 🎯 Objetivos de Aprendizado

Ao concluir o curso, o aluno será capaz de:
- Criar, atualizar e reverter Deployments em produção
- Expor aplicações via Services e Gateway API
- Gerenciar configurações com ConfigMaps e Secrets de forma segura
- Configurar auto-scaling com HPA
- Diagnosticar e resolver os problemas mais comuns em ambientes K8s
- Fazer deploy de uma aplicação completa com todas as boas práticas

### 📚 Estrutura Modular

```
MÓDULO 0 — Fundação
MÓDULO 1 — Workloads: Pods e Deployments
MÓDULO 2 — Networking: Services e Gateway API 
MÓDULO 3 — Configuração: ConfigMaps e Secrets 
MÓDULO 4 — Escalabilidade: HPA 
MÓDULO 5 — Troubleshooting 
MÓDULO 6 — Projeto Final 
────────────────────────────────
```

---

## 📁 ARQUIVOS DE EXEMPLO

Todos os manifestos YAML estão organizados no diretório `examples/`. Aqui está a referência completa:

### Fundação e Workloads
- `01-simple-nginx-pod.yaml` — Pod simples nginx (Aula 02)
- `02-nginx-deployment.yaml` — Deployment com 3 réplicas (Aula 03)
- `03-nginx-deployment-rolling.yaml` — RollingUpdate zero-downtime (Aula 04)
- `nginx-com-probes.yaml` — Health checks completos (Aula 05)

### Networking
- `04-nginx-service.yaml` — Service ClusterIP (Aula 06)
- `05-nginx-service-nodeport.yaml` — Service NodePort (Aula 06)
- `08-nginx-gateway-api.yaml` — Gateway + HTTPRoute (Aula 07)
- `http-route.yaml` — HTTPRoute standalone com IP fixo (referência)

### Configuração
- `06-nginx-configmap.yaml` — ConfigMap com nginx.conf (Aula 08)
- `07-nginx-deployment-configmap.yaml` — Deployment montando ConfigMap (Aula 08)
- `configmap-envvars.yaml` — ConfigMap via variáveis de ambiente (Aula 08)
- `10-nginx-secrets.yaml` — Secret Opaque (Aula 09)
- `11-nginx-deployment-secrets.yaml` — Deployment consumindo Secrets (Aula 09)
- `nginx-com-secrets.yaml` — Secret + Deployment all-in-one (alternativa aos arquivos 10 e 11)
- `12-nginx-resources.yaml` — Namespace + Quota + LimitRange + Deployment (Aula 10)

### Escalabilidade
- `09-nginx-hpa.yaml` — HorizontalPodAutoscaler (Aula 11)
- `k6-nginx-load.yaml` — Teste de carga com k6 (Aula 11)

### Infraestrutura
- `kind-gateway.yaml` — Configuração kind multi-node (Aula 01, 07)
- `kind-config.yaml` — Configuração kind com port mapping (referência)

### Troubleshooting
- `nginx-sem-config.yaml` — Pod com CreateContainerConfigError (Aula 12)
- `tshoot01.yaml` — Pod com CrashLoopBackOff (Aula 12)

---

## PARTE 3 — TÓPICOS DE CADA AULA

### MÓDULO 0 — Fundação

| Aula | Título | Tópicos |
|------|--------|---------|
| 01 | Setup do Ambiente e Conceitos Core | Instalação kubectl/kind, arquitetura K8s (control plane vs workers), kubectl básico, namespaces, contextos |
| 02 | Anatomia de um Pod | Spec de Pod, ciclo de vida, containers múltiplos, init containers, probes (liveness/readiness/startup), kubectl exec/logs |

### MÓDULO 1 — Workloads

| Aula | Título | Tópicos |
|------|--------|---------|
| 03 | ReplicaSets e Deployments | ReplicaSet, Deployment como abstração, Labels e Selectors, kubectl rollout |
| 04 | Estratégias de Deploy e Rollback | RollingUpdate (maxSurge/maxUnavailable), Recreate, rollback, histórico de revisões, anotações |
| 05 | Health Checks | Liveness/readiness/startup probes, quebrar e consertar nginx, rolling update com probe |

### MÓDULO 2 — Networking

| Aula | Título | Tópicos |
|------|--------|---------|
| 06 | Services e DNS Interno | port-forward, ClusterIP, NodePort, LoadBalancer, Headless Service, kube-dns, FQDN interno |
| 07 | Gateway API | GatewayClass, Gateway, HTTPRoute, cloud-provider-kind, roteamento por host/path, nip.io |

### MÓDULO 3 — Configuração

| Aula | Título | Tópicos |
|------|--------|---------|
| 08 | ConfigMaps | Criação (yaml, kubectl, from-file), consumo via env vars, consumo via volume, hot-reload |
| 09 | Secrets | Tipos de Secret, base64 vs encryption at rest, uso via env e volume, External Secrets Operator (introdução) |
| 10 | Resource Requests, Limits e QoS | CPU/Memory requests vs limits, QoS classes (Guaranteed/Burstable/BestEffort), LimitRange, ResourceQuota |

### MÓDULO 4 — Escalabilidade

| Aula | Título | Tópicos |
|------|--------|---------|
| 11 | Horizontal Pod Autoscaler (HPA) | requests/limits como base do HPA, metrics-server, HPA v2, CPU scaling, behavior (scaleUp/scaleDown) |

### MÓDULO 5 — Troubleshooting

| Aula | Título | Tópicos |
|------|--------|---------|
| 12 | Debugging de Pods, Workloads e Rede | CrashLoopBackOff, ImagePullBackOff, OOMKilled, CreateContainerConfigError, Service sem endpoints, Gateway HTTPRoute, NetworkPolicy, kubectl describe/logs/exec, netshoot |
| 13 | Produtividade com kubectl | kubeconfig, kubectx, kubens, stern, krew, kubectl-foreach, kubectl neat/tree, k9s, aliases |

### MÓDULO 6 — Projeto Final

| Aula | Título | Tópicos |
|------|--------|---------|
| 14 | Desafio | Deploy completo do Cable Force: namespace, Gateway API, Redis, frontend, backend, sticky sessions, HPA, PDB, ResourceQuota |

---

## PARTE 4 — CONTEÚDO COMPLETO DAS AULAS

---

## 🧵 Fio Condutor: nginx-alpine

Ao longo deste curso, o **nginx** é nosso companheiro de aprendizado. Cada aula evolui o mesmo manifesto, partindo de um Pod simples até uma aplicação production-ready com HPA, ConfigMaps e Gateway API.

| Aula | Evolução | Arquivo |
|------|----------|---------|
| 02 | Pod simples | `examples/01-simple-nginx-pod.yaml` |
| 03 | Deployment (3 réplicas) | `examples/02-nginx-deployment.yaml` |
| 04 | RollingUpdate zero-downtime | `examples/03-nginx-deployment-rolling.yaml` |
| 05 | Health checks + probes | `examples/nginx-com-probes.yaml` |
| 06 | Service ClusterIP + NodePort | `examples/04-nginx-service.yaml` / `examples/05-nginx-service-nodeport.yaml` |
| 07 | Gateway API + nip.io | `examples/08-nginx-gateway-api.yaml` |
| 08 | ConfigMap com nginx.conf | `examples/06-nginx-configmap.yaml` + `examples/07-nginx-deployment-configmap.yaml` |
| 11 | HPA autoscaling | `examples/09-nginx-hpa.yaml` |

---

# 🟦 MÓDULO 0 — FUNDAÇÃO

---

## AULA 01 — Setup do Ambiente e Conceitos Core

### 🎯 Objetivos da Aula
- Ter o ambiente de desenvolvimento funcional
- Entender a arquitetura do Kubernetes
- Dominar os comandos kubectl essenciais

---

### 📖 Teoria

#### O que é Kubernetes?

Kubernetes (K8s) é um orquestrador de containers open-source que automatiza o deploy, escalonamento e operação de aplicações em containers. Ele resolve o problema de rodar múltiplos containers em múltiplas máquinas de forma confiável.

**Problemas que o K8s resolve:**
- "Meu container caiu em produção e ninguém percebeu" → Self-healing
- "Preciso de mais instâncias agora, Black Friday chegou" → Auto-scaling
- "Como faço deploy sem downtime?" → Rolling updates
- "Como distribuo carga entre instâncias?" → Load balancing automático

#### Arquitetura do Cluster

```
┌──────────────────────────────────────────────────────────┐
│                     CONTROL PLANE                        │
│  ┌──────────────┐ ┌──────────────┐ ┌──────────────────┐  │
│  │  API Server  │ │  Scheduler   │ │Controller Manager│  │
│  └──────────────┘ └──────────────┘ └──────────────────┘  │
│  ┌──────────────────────────────────────────────────────┐│
│  │                      etcd                            ││
│  └──────────────────────────────────────────────────────┘│
└──────────────────────────────────────────────────────────┘
           │                    │
    ┌──────┴──────┐      ┌──────┴──────┐
    │  WORKER 1   │      │  WORKER 2   │
    │  ┌────────┐ │      │  ┌────────┐ │
    │  │kubelet │ │      │  │kubelet │ │
    │  │kube-   │ │      │  │kube-   │ │
    │  │proxy   │ │      │  │proxy   │ │
    │  └────────┘ │      │  └────────┘ │
    │  [pods...]  │      │  [pods...]  │
    └─────────────┘      └─────────────┘
```

**Componentes do Control Plane:**
- **API Server:** Ponto central de comunicação. Todo comando `kubectl` fala com ele.
- **etcd:** Banco de dados distribuído. Armazena todo o estado do cluster. *Perder o etcd = perder o cluster.*
- **Scheduler:** Decide em qual nó cada Pod vai rodar baseado em recursos disponíveis.
- **Controller Manager:** Loops de controle que garantem o estado desejado (ex: "sempre 3 réplicas").

**Componentes dos Worker Nodes:**
- **kubelet:** Agente que roda em cada nó. Garante que os containers estejam rodando conforme especificado.
- **kube-proxy:** Gerencia regras de rede (iptables/ipvs) para Services.
- **Container Runtime:** containerd ou CRI-O — executa os containers de fato.

#### O Modelo Declarativo

Em Kubernetes, você **declara o estado desejado** e o cluster trabalha para atingi-lo e mantê-lo.

```
Você diz: "Quero 3 réplicas do nginx rodando"
          ↓
K8s garante: se um pod morrer, outro nasce
             se o nó cair, pods são recriados em outro nó
             se você escalar para 5, mais 2 são criados
```

---

### 🛠️ Setup do Ambiente

#### Instalar kubectl

```bash
# Linux (via curl)
curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl"
chmod +x kubectl
sudo mv kubectl /usr/local/bin/

# macOS (via Homebrew)
brew install kubectl

# Verificar instalação
kubectl version --client
```

#### Instalar kind (Kubernetes in Docker)

```bash
# Linux/macOS
curl -Lo ./kind https://kind.sigs.k8s.io/dl/v0.23.0/kind-linux-amd64
chmod +x ./kind
sudo mv ./kind /usr/local/bin/

# macOS via Homebrew
brew install kind
```

#### Criar o Cluster

```bash
# Criar cluster com configuração multi-node usando o arquivo de exemplo
kind create cluster --config examples/kind-gateway.yaml --name meu-cluster

# Verificar que o cluster está funcionando
kubectl cluster-info
kubectl get nodes
```

**Saída esperada:**
```
NAME                       STATUS   ROLES           AGE   VERSION
meu-cluster-control-plane  Ready    control-plane   60s   v1.29.0
meu-cluster-worker         Ready    <none>          45s   v1.29.0
meu-cluster-worker2        Ready    <none>          45s   v1.29.0
```

---

### 🔧 kubectl Essencial

```bash
# ──── INFORMAÇÕES DO CLUSTER ────
kubectl cluster-info                    # Info do cluster
kubectl get nodes                       # Listar nós
kubectl get nodes -o wide               # Com mais detalhes (IP, OS, runtime)
kubectl describe node <nome>            # Detalhes de um nó

# ──── ESTRUTURA DE COMANDOS ────
# kubectl <verbo> <recurso> [nome] [flags]
kubectl get pods                        # Lista pods no namespace default
kubectl get pods -n kube-system         # Pods no namespace kube-system
kubectl get pods -A                     # Pods em todos os namespaces
kubectl get all                         # Todos os recursos no namespace

# ──── NAMESPACES ────
kubectl get namespaces                  # Listar namespaces
kubectl create namespace meu-app        # Criar namespace
kubectl config set-context --current --namespace=meu-app  # Trocar namespace padrão

# ──── OUTPUTS ÚTEIS ────
kubectl get pods -o wide               # Mostra IPs e nós
kubectl get pods -o yaml               # Manifesto YAML completo
kubectl get pods -o json               # Em JSON
kubectl get pods --show-labels         # Mostra labels

# ──── CONTEXTOS ────
kubectl config get-contexts            # Listar contextos disponíveis
kubectl config use-context <context>   # Trocar de cluster/contexto
kubectl config current-context         # Ver contexto atual
```

#### Aliases que vão salvar seu tempo

```bash
# Adicione ao seu ~/.bashrc ou ~/.zshrc
alias k='kubectl'
alias kgp='kubectl get pods'
alias kgpa='kubectl get pods -A'
alias kgn='kubectl get nodes'
alias kdp='kubectl describe pod'
alias klf='kubectl logs -f'

# Auto-complete
source <(kubectl completion bash)   # bash
source <(kubectl completion zsh)    # zsh
```

---

### ✅ Exercícios

**Exercício 1.1 — Exploração guiada**

> **Imperativo vs Declarativo — Entendendo a diferença**
>
> No Kubernetes, você pode interagir com o cluster de duas formas:
>
> **Imperativo:** você diz *o que fazer* diretamente, o comando é executado imediatamente e não fica registrado em nenhum arquivo.
> ```bash
> kubectl run nginx --image=nginx:1.28-alpine   # cria um pod agora
> kubectl scale deployment web --replicas=5  # escala agora
> kubectl create namespace dev               # cria agora
> ```
> Útil para: exploração rápida, debug, tarefas únicas, aprendizado.
> Desvantagem: não é reproduzível, não entra no controle de versão.
>
> **Declarativo:** você descreve o *estado desejado* em um arquivo YAML e aplica com `kubectl apply`. O Kubernetes se encarrega de atingir e manter esse estado.
> ```bash
> kubectl apply -f deployment.yaml    # cria ou atualiza conforme o arquivo
> kubectl apply -f .                  # aplica todos os YAMLs do diretório
> ```
> Útil para: ambientes de produção, CI/CD, controle de versão, reprodutibilidade.
> Vantagem: qualquer pessoa pode recriar o ambiente do zero a partir dos arquivos.
>
> **Regra prática:** use imperativo para aprender e depurar; use declarativo para tudo que vai para produção ou repositório Git.

```bash
# Execute cada comando e observe a saída:
kubectl get nodes -o wide
kubectl get namespaces
kubectl get pods -n kube-system
kubectl describe node $(kubectl get nodes --no-headers | head -1 | awk '{print $1}')
```
Pergunta: Quantos pods de sistema você consegue identificar? O que cada um faz?

**Exercício 1.2 — Crie seu namespace**
```bash
# Crie um namespace com seu nome
kubectl create namespace seu-nome

# Configure como default para esta sessão
kubectl config set-context --current --namespace=seu-nome

# Confirme que está no namespace correto
kubectl config view --minify | grep namespace
```

**🔴 Desafio 1.3 — Sem ajuda!**
Descubra como listar todos os recursos de todos os namespaces de uma vez, mostrando o TIPO do recurso, o NOME e o NAMESPACE em formato de tabela. Dica: existe um flag que faz isso.

<details>
<summary>💡 Precisa de ajuda? Clique aqui para ver a solução</summary>

```bash
# O flag -A (ou --all-namespaces) lista recursos de todos os namespaces
kubectl get all -A

# Para ver mais detalhes em formato wide:
kubectl get all -A -o wide

# Para listar tipos específicos de recursos:
kubectl get pods,services,deployments -A
```

O flag `-A` é equivalente a `--all-namespaces` e funciona com qualquer comando `kubectl get`.
</details>

---

## AULA 02 — Anatomia de um Pod

### 🎯 Objetivos da Aula
- Entender a estrutura de um Pod em YAML
- Configurar health checks (probes)
- Usar init containers e sidecars
- Acessar logs e shells em containers

---

### 📖 Teoria

#### O que é um Pod?

Pod é a **menor unidade deployável** no Kubernetes. É um wrapper em torno de um ou mais containers que compartilham:
- **Rede:** mesmo IP, mesma interface de rede, mesma pilha de portas
- **Storage:** podem montar os mesmos volumes
- **Ciclo de vida:** são criados e destruídos juntos

**Regra de ouro:** Um Pod = Um processo principal. Use múltiplos containers no mesmo Pod apenas quando eles **precisam** compartilhar recursos (padrões sidecar, ambassador, adapter).

#### Ciclo de Vida do Pod

```
Pending → Running → Succeeded
                  ↘ Failed
                  ↘ Unknown
```

| Fase | Descrição |
|------|-----------|
| `Pending` | Aguardando agendamento ou download de imagem |
| `Running` | Pelo menos 1 container rodando |
| `Succeeded` | Todos containers terminaram com código 0 |
| `Failed` | Pelo menos 1 container terminou com erro |
| `Unknown` | Estado não pôde ser determinado (nó com problema) |

**Status de containers** (mais granular que o status do Pod):
- `Waiting` → esperando (ex: `ContainerCreating`, `ImagePullBackOff`)
- `Running` → executando normalmente
- `Terminated` → encerrou (verifique `exitCode`)

#### Health Checks (Probes)

Kubernetes oferece 3 tipos de probe:

```
┌─────────────────────────────────────────────────────────┐
│  LIVENESS PROBE                                         │
│  "Meu container está vivo?"                             │
│  Se falhar → K8s REINICIA o container                   │
├─────────────────────────────────────────────────────────┤
│  READINESS PROBE                                        │
│  "Meu container está pronto para receber tráfego?"      │
│  Se falhar → K8s REMOVE o pod do Service (sem restart)  │
├─────────────────────────────────────────────────────────┤
│  STARTUP PROBE                                          │
│  "App ainda está inicializando?"                        │
│  Enquanto falha → K8s aguarda (não executa liveness)    │
│  Útil para apps lentas para iniciar                     │
└─────────────────────────────────────────────────────────┘
```

---

### 📄 Exemplos YAML

#### Pod Simples — nosso ponto de partida

Este é o arquivo `examples/01-simple-nginx-pod.yaml`. Ele será a base de toda a nossa jornada.

```yaml
# examples/01-simple-nginx-pod.yaml
apiVersion: v1
kind: Pod
metadata:
  name: nginx-alpine
  labels:
    app: nginx
    version: alpine
spec:
  containers:
  - name: nginx
    image: nginx:1.28-alpine
    ports:
    - containerPort: 80
      protocol: TCP
```

> **Por que nginx:1.28-alpine?** A variante `alpine` é ~10x menor que a `nginx:latest`, inicia mais rápido e tem menos superfície de ataque — um hábito importante desde o início.

#### Pod com Health Checks Completos

Evoluindo o Pod simples com probes de saúde:

```yaml
# pod-com-probes.yaml
apiVersion: v1
kind: Pod
metadata:
  name: nginx-alpine
  labels:
    app: nginx
    version: alpine
spec:
  containers:
    - name: nginx
      image: nginx:1.28-alpine
      ports:
        - containerPort: 80
          protocol: TCP

      # Liveness: se falhar 3x → K8s reinicia o container
      livenessProbe:
        httpGet:
          path: /
          port: 80
        periodSeconds: 10
        failureThreshold: 3

      # Readiness: se falhar → K8s remove o pod do Service (sem restart)
      readinessProbe:
        httpGet:
          path: /
          port: 80
        initialDelaySeconds: 5
        periodSeconds: 5
        failureThreshold: 3
        successThreshold: 1

      # Startup Probe: aguarda até 5min para a app iniciar (apps lentas)
      startupProbe:
        httpGet:
          path: /
          port: 80
        failureThreshold: 30      # 30 tentativas
        periodSeconds: 10         # a cada 10s = 300s = 5min máx
```

#### Pod com Init Container e Sidecar

```yaml
# pod-init-sidecar.yaml
apiVersion: v1
kind: Pod
metadata:
  name: nginx-com-init
  labels:
    app: nginx
    version: alpine
spec:
  # Init container: prepara conteúdo ANTES do nginx iniciar
  # Deve completar com sucesso para o Pod continuar
  initContainers:
    - name: preparar-conteudo
      image: busybox:1.36
      command:
        - sh
        - -c
        - |
          echo "Gerando index.html dinâmico..."
          cat > /usr/share/nginx/html/index.html <<EOF
          <html><body>
          <h1>nginx-alpine inicializado em $(date)</h1>
          <p>Conteúdo preparado pelo init container</p>
          </body></html>
          EOF
          echo "Pronto!"
      volumeMounts:
        - name: html
          mountPath: /usr/share/nginx/html

  containers:
    # Container principal: nginx serve o conteúdo preparado pelo init
    - name: nginx
      image: nginx:1.28-alpine
      ports:
        - containerPort: 80
      volumeMounts:
        - name: html
          mountPath: /usr/share/nginx/html

    # Sidecar: container auxiliar que roda junto ao nginx
    # Exemplo: coleta logs do nginx e os envia para sistema central
    - name: log-collector
      image: busybox:1.36
      command: ["sh", "-c", "tail -f /var/log/nginx/access.log 2>/dev/null || sleep infinity"]
      volumeMounts:
        - name: logs
          mountPath: /var/log/nginx

  volumes:
    - name: html
      emptyDir: {}
    - name: logs
      emptyDir: {}
```

---

### 🔧 Comandos kubectl para Pods

```bash
# ──── CRIAR E INSPECIONAR ────
kubectl apply -f pod-simples.yaml           # Criar pod a partir de YAML
kubectl run teste --image=nginx:1.28-alpine        # Criar pod imperativo (útil para debug)
kubectl get pod nginx-pod                   # Status do pod
kubectl get pod nginx-pod -o wide           # Com IP e nó
kubectl describe pod nginx-pod             # Detalhes completos e eventos

# ──── LOGS ────
kubectl logs nginx-pod                      # Logs do pod (único container)
kubectl logs nginx-pod -c nginx            # Logs de container específico
kubectl logs nginx-pod -f                  # Follow (stream ao vivo)
kubectl logs nginx-pod --previous          # Logs do container anterior (após crash)
kubectl logs nginx-pod --tail=100          # Últimas 100 linhas
kubectl logs nginx-pod --since=1h         # Logs da última hora

# ──── ACESSO AO CONTAINER ────
kubectl exec -it nginx-pod -- bash         # Shell interativo
kubectl exec -it nginx-pod -- sh           # Se bash não existir
kubectl exec nginx-pod -- curl localhost   # Executar comando sem shell interativo

# ──── COPIAR ARQUIVOS ────
kubectl cp nginx-pod:/etc/nginx/nginx.conf ./nginx.conf    # Pod → local
kubectl cp ./meu-arquivo.txt nginx-pod:/tmp/               # Local → pod

# ──── PORT FORWARD (acesso local ao pod) ────
kubectl port-forward pod/nginx-pod 8080:80    # localhost:8080 → pod:80

# ──── DELETAR ────
kubectl delete pod nginx-pod
kubectl delete -f pod-simples.yaml
```

---

### ✅ Exercícios

**Exercício 2.1 — Pod com probes**

Use o `examples/01-simple-nginx-pod.yaml` como base e adicione liveness e readiness probes:

```bash
# Aplique o pod base
kubectl apply -f examples/01-simple-nginx-pod.yaml

# Verifique o status
kubectl get pod nginx-alpine -w

# Observe os eventos de probe
kubectl describe pod nginx-alpine | grep -A 10 "Conditions"
```

Depois, evolua adicionando as probes ao YAML e aplique novamente:

```bash
kubectl apply -f pod-com-probes.yaml
kubectl get pod -w   # Watch o status em tempo real
```

**Exercício 2.2 — Exploração de logs**

```bash
# Crie um pod que gera logs
kubectl run gerador-logs \
  --image=busybox:1.36 \
  --restart=Never \
  -- sh -c 'for i in $(seq 1 20); do echo "Log linha $i - $(date)"; sleep 2; done'

# Acompanhe os logs em tempo real
kubectl logs -f gerador-logs
```

**🔴 Desafio 2.3 — Init Container com nginx-alpine**

Evoluindo o `examples/01-simple-nginx-pod.yaml`, crie um Pod chamado `nginx-com-init` que:
1. Tenha um init container (`busybox:1.36`) que escreve um `index.html` customizado em `/usr/share/nginx/html/`
2. O container principal (`nginx:1.28-alpine`) monte esse volume e sirva o arquivo
3. Use `kubectl exec` para verificar que o arquivo existe no container principal
4. Teste o conteúdo via `kubectl port-forward`:

```bash
kubectl port-forward pod/nginx-com-init 8080:80
curl http://localhost:8080/
```

**Dica:** o volume `emptyDir` compartilha dados entre containers do mesmo Pod.

<details>
<summary>💡 Precisa de ajuda? Clique aqui para ver a solução</summary>

```yaml
# nginx-com-init.yaml
apiVersion: v1
kind: Pod
metadata:
  name: nginx-com-init
  labels:
    app: nginx
    version: alpine
spec:
  initContainers:
  - name: preparar-conteudo
    image: busybox:1.36
    command:
    - sh
    - -c
    - |
      echo "Gerando index.html customizado..."
      cat > /usr/share/nginx/html/index.html <<EOF
      <html><body>
      <h1>nginx-alpine com Init Container</h1>
      <p>Conteúdo preparado em $(date)</p>
      </body></html>
      EOF
      echo "Pronto!"
    volumeMounts:
    - name: html
      mountPath: /usr/share/nginx/html
  
  containers:
  - name: nginx
    image: nginx:1.28-alpine
    ports:
    - containerPort: 80
    volumeMounts:
    - name: html
      mountPath: /usr/share/nginx/html
  
  volumes:
  - name: html
    emptyDir: {}
```

```bash
# Aplicar e testar
kubectl apply -f nginx-com-init.yaml
kubectl get pod nginx-com-init -w

# Verificar o arquivo dentro do container
kubectl exec nginx-com-init -- cat /usr/share/nginx/html/index.html

# Testar via port-forward
kubectl port-forward pod/nginx-com-init 8080:80
curl http://localhost:8080/
```
</details>

---

# 🟦 MÓDULO 1 — WORKLOADS

---

## AULA 03 — ReplicaSets e Deployments

### 🎯 Objetivos da Aula
- Entender por que não usamos Pods diretamente
- Criar e gerenciar Deployments
- Dominar Labels e Selectors
- Escalar aplicações

---

### 📖 Teoria

#### Por que não usar Pods diretamente?

Pods são **efêmeros**. Se você criar um Pod e o nó morrer, aquele Pod some para sempre. Ninguém o recria.

```
Pod criado manualmente → nó falha → Pod some → App fora do ar 💀
```

É por isso que existem os **controllers**: objetos que gerenciam o ciclo de vida dos Pods.

#### ReplicaSet

ReplicaSet garante que um número específico de réplicas de um Pod esteja rodando a qualquer momento. Ele usa **Labels e Selectors** para saber quais Pods gerenciar.

```
ReplicaSet: "Quero 3 pods com label app=nginx"
    ↓
Se encontrar 2 → cria 1 mais
Se encontrar 4 → mata 1
Se 1 morrer → cria outro
```

#### Deployment = ReplicaSet + Atualizações

Deployment é uma abstração acima do ReplicaSet que adiciona:
- **Rolling Updates:** troca pods gradualmente, sem downtime
- **Rollback:** volta para versão anterior com um comando
- **Histórico de revisões:** auditoria de mudanças

```
Deployment
    └── ReplicaSet (versão atual) → [Pod, Pod, Pod]
    └── ReplicaSet (versão anterior) → [] (mantido para rollback)
```

**Na prática: sempre use Deployment, nunca crie ReplicaSet diretamente.**

#### Labels e Selectors

Labels são pares chave-valor arbitrários em qualquer objeto K8s. Selectors filtram objetos por labels.

```yaml
labels:              # O que eu sou
  app: nginx
  versao: "1.25"
  ambiente: producao
  
selector:            # Quem eu gerencio
  matchLabels:
    app: nginx
```

**Boas práticas de labels:**
```yaml
labels:
  app.kubernetes.io/name: nginx          # Nome da app
  app.kubernetes.io/version: "1.25"      # Versão
  app.kubernetes.io/component: frontend  # Componente
  app.kubernetes.io/part-of: meu-sistema # Sistema maior
  app.kubernetes.io/managed-by: helm     # Ferramenta de gestão
  environment: production                # Ambiente
```

---

### 📄 Exemplos YAML

#### Deployment — evoluindo o Pod para múltiplas réplicas

Este é o arquivo `examples/02-nginx-deployment.yaml`. Pegamos o Pod da aula anterior e o envolvemos em um Deployment de 3 réplicas:

```yaml
# examples/02-nginx-deployment.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx-alpine
  labels:
    app: nginx
    version: alpine
spec:
  replicas: 3
  selector:
    matchLabels:
      app: nginx
      version: alpine
  template:
    metadata:
      labels:
        app: nginx
        version: alpine
    spec:
      containers:
      - name: nginx
        image: nginx:1.28-alpine
        ports:
        - containerPort: 80
          protocol: TCP
```

> Compare com `01-simple-nginx-pod.yaml`: o **template.spec** é idêntico ao spec do Pod! O Deployment apenas adiciona `replicas`, `selector` e o controle de ciclo de vida.

---

### 🔧 Comandos para Deployments

```bash
# ──── CRIAR A PARTIR DO ARQUIVO DE EXEMPLO ────
kubectl apply -f examples/02-nginx-deployment.yaml
kubectl get deployments                           # Lista deployments
kubectl get deployment nginx-alpine
kubectl get rs                                    # Lista ReplicaSets gerados

# ──── ESCALAR ────
kubectl scale deployment nginx-alpine --replicas=5    # Imperativo
# Ou edite o YAML e faça kubectl apply (melhor prática)

# ──── INSPECIONAR ────
kubectl describe deployment nginx-alpine
kubectl get pods -l app=nginx                     # Pods com label específica
kubectl get pods -l app=nginx,version=alpine      # Múltiplas labels
kubectl get pods --show-labels                    # Mostrar todas labels

# ──── ROLLOUT ────
kubectl rollout status deployment/nginx-alpine    # Status do rollout atual
kubectl rollout history deployment/nginx-alpine   # Histórico de revisões
kubectl rollout undo deployment/nginx-alpine      # Rollback para revisão anterior
kubectl rollout undo deployment/nginx-alpine --to-revision=2  # Rollback específico

# ──── ATUALIZAR IMAGEM ────
kubectl set image deployment/nginx-alpine nginx=nginx:1.29-alpine   # Imperativo
# Melhor: editar o YAML e fazer apply

# ──── VERIFICAR RELAÇÃO Deployment → ReplicaSet → Pod ────
kubectl get deploy,rs,pods -l app=nginx
```

---

### ✅ Exercícios

**Exercício 3.1 — Seu primeiro Deployment**

```bash
# 1. Aplique o deployment nginx-alpine
kubectl apply -f examples/02-nginx-deployment.yaml

# 2. Observe os pods sendo criados (3 réplicas)
kubectl get pods -w

# 3. Verifique a relação Deployment → ReplicaSet → Pods
kubectl get deploy,rs,pods -l app=nginx

# 4. Escale para 5 réplicas e observe
kubectl scale deployment nginx-alpine --replicas=5
kubectl get pods -w
```

**Exercício 3.2 — Resiliência**

```bash
# Delete um pod manualmente e observe o ReplicaSet recriar
POD=$(kubectl get pods -l app=nginx -o name | head -1)
kubectl delete $POD
kubectl get pods -w   # Observe um novo pod sendo criado automaticamente
```

**🔴 Desafio 3.3**

A partir do `examples/02-nginx-deployment.yaml`, crie uma variante chamada `nginx-staging` com:
- Labels: `app=nginx`, `version=alpine`, `environment=staging`
- 2 réplicas
- Readiness probe no path `/` porta 80
- Resources: 50m CPU / 32Mi memória (request)

Depois: verifique que `kubectl get pods -l environment=staging` lista apenas os pods do staging.

<details>
<summary>💡 Precisa de ajuda? Clique aqui para ver a solução</summary>

```yaml
# nginx-staging.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx-staging
  labels:
    app: nginx
    version: alpine
    environment: staging
spec:
  replicas: 2
  selector:
    matchLabels:
      app: nginx
      version: alpine
      environment: staging
  template:
    metadata:
      labels:
        app: nginx
        version: alpine
        environment: staging
    spec:
      containers:
      - name: nginx
        image: nginx:1.28-alpine
        ports:
        - containerPort: 80
          protocol: TCP
        resources:
          requests:
            cpu: "50m"
            memory: "32Mi"
        readinessProbe:
          httpGet:
            path: /
            port: 80
          initialDelaySeconds: 5
          periodSeconds: 5
```

```bash
# Aplicar e verificar
kubectl apply -f nginx-staging.yaml
kubectl get deployments -l environment=staging
kubectl get pods -l environment=staging
kubectl get pods -l environment=staging --show-labels
```
</details>

---

## AULA 04 — Estratégias de Deploy e Rollback

### 🎯 Objetivos da Aula
- Entender RollingUpdate e seus parâmetros
- Fazer deploys seguros em produção
- Executar rollback rapidamente
- Manter histórico com anotações

---

### 📖 Teoria

#### Estratégias de Atualização

**RollingUpdate (padrão e recomendada)**

Substitui Pods gradualmente. Zero downtime se configurada corretamente.

```
Versão atual: [v1] [v1] [v1] [v1]
Rollout inicia:
Passo 1:        [v1] [v1] [v1] [v2]   (maxSurge=1)
Passo 2:        [v1] [v1] [v2] [v2]   (mata um v1)
Passo 3:        [v1] [v2] [v2] [v2]
Passo 4:        [v2] [v2] [v2] [v2]   ✅ Concluído
```

Parâmetros críticos:
- `maxSurge`: quantos pods EXTRAS podem existir durante a atualização
- `maxUnavailable`: quantos pods podem ficar INDISPONÍVEIS durante a atualização

```yaml
strategy:
  type: RollingUpdate
  rollingUpdate:
    maxSurge: 1         # Pode ter no máximo replicas+1 pods
    maxUnavailable: 0   # Zero downtime: nunca derruba sem ter o novo pronto
```

**Recreate**

Mata TODOS os pods antes de criar os novos. Causa downtime. Use apenas quando:
- A nova versão é incompatível com a anterior (ex: mudança de schema de banco)
- Você tem uma janela de manutenção planejada

```yaml
strategy:
  type: Recreate
```

#### Golden Rules para Deploys Seguros

1. **Sempre defina readiness probe** — o RollingUpdate espera o pod estar "ready" antes de continuar
2. **`maxUnavailable: 0` + `maxSurge: 1`** — zero downtime garantido
3. **Sempre anote o motivo da mudança** — use `kubernetes.io/change-cause`
4. **Teste em staging primeiro** — óbvio, mas precisa ser dito

---

### 📄 Exemplos YAML

#### Deployment com RollingUpdate — evoluindo o nginx-alpine

Este é o arquivo `examples/03-nginx-deployment-rolling.yaml`. Pegamos o `02-nginx-deployment.yaml` e adicionamos a estratégia de zero downtime:

```yaml
# examples/03-nginx-deployment-rolling.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx-alpine
  labels:
    app: nginx
    version: alpine
spec:
  replicas: 3
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 1         # 3 réplicas → pode ter até 4 durante o deploy
      maxUnavailable: 0   # Nunca menos que 3 prontos para receber tráfego
  selector:
    matchLabels:
      app: nginx
      version: alpine
  template:
    metadata:
      labels:
        app: nginx
        version: alpine
    spec:
      containers:
      - name: nginx
        image: nginx:1.28-alpine
        ports:
        - containerPort: 80
          protocol: TCP
```

> **Antes vs depois:** compare com `02-nginx-deployment.yaml` — a única diferença é o bloco `strategy`. Isso é suficiente para garantir zero downtime.

#### Deployment production-ready com anotações e graceful shutdown

Para ambientes reais, evoluímos ainda mais adicionando anotações, `minReadySeconds` e `preStop`:

```yaml
# nginx-deployment-prod.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx-alpine
  labels:
    app: nginx
    version: alpine
  annotations:
    kubernetes.io/change-cause: "nginx:1.28-alpine — deploy inicial zero-downtime"
spec:
  replicas: 3
  revisionHistoryLimit: 10
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 1
      maxUnavailable: 0
  selector:
    matchLabels:
      app: nginx
      version: alpine
  template:
    metadata:
      labels:
        app: nginx
        version: alpine
    spec:
      minReadySeconds: 10              # Aguarda 10s após Ready antes de continuar o rollout
      terminationGracePeriodSeconds: 30
      containers:
      - name: nginx
        image: nginx:1.28-alpine
        ports:
        - containerPort: 80
          protocol: TCP
        lifecycle:
          preStop:
            exec:
              command: ["sleep", "5"]  # Dá tempo para o Service remover o endpoint
        readinessProbe:
          httpGet:
            path: /
            port: 80
          initialDelaySeconds: 5
          periodSeconds: 5
          failureThreshold: 3
        livenessProbe:
          httpGet:
            path: /
            port: 80
          periodSeconds: 10
          failureThreshold: 3
        resources:
          requests:
            memory: "32Mi"
            cpu: "50m"
          limits:
            memory: "64Mi"
            cpu: "100m"
```

---

### 🔧 Workflow de Deploy e Rollback

```bash
# ──── PASSO 1: aplique o deployment com RollingUpdate ────
kubectl apply -f examples/03-nginx-deployment-rolling.yaml

# ──── PASSO 2: simule um deploy de nova versão ────
# Opção imperativa (para testar):
kubectl set image deployment/nginx-alpine nginx=nginx:1.29-alpine

# Opção declarativa (melhor prática — edite o YAML e aplique):
# Mude image: nginx:1.28-alpine → nginx:1.29-alpine no YAML e:
kubectl apply -f examples/03-nginx-deployment-rolling.yaml

# Monitore o rollout em tempo real
kubectl rollout status deployment/nginx-alpine
# Saída: Waiting for deployment "nginx-alpine" rollout to finish: 1 out of 3 new replicas...
# Saída: deployment "nginx-alpine" successfully rolled out

# ──── HISTÓRICO ────
kubectl rollout history deployment/nginx-alpine
# REVISION  CHANGE-CAUSE
# 1         <none>
# 2         nginx:1.29-alpine — atualização de versão

# Ver detalhes de uma revisão específica
kubectl rollout history deployment/nginx-alpine --revision=2

# ──── ROLLBACK RÁPIDO ────
kubectl rollout undo deployment/nginx-alpine           # Volta para revisão anterior
kubectl rollout undo deployment/nginx-alpine --to-revision=1  # Revisão específica

# Monitorar o rollback
kubectl rollout status deployment/nginx-alpine

# ──── PARAR / RETOMAR ROLLOUT ────
kubectl rollout pause deployment/nginx-alpine    # Pausa no meio do rollout
kubectl rollout resume deployment/nginx-alpine   # Retoma

# ──── RESTART SEM MUDANÇA DE IMAGEM ────
# Útil para recarregar ConfigMaps, forçar pull da imagem, etc.
kubectl rollout restart deployment/nginx-alpine
```

---

### ✅ Exercícios

**Exercício 4.1 — Observar o RollingUpdate**

```bash
# Terminal 1: observe os pods em tempo real
watch kubectl get pods -l app=nginx

# Terminal 2: aplique o deployment com RollingUpdate e faça uma atualização
kubectl apply -f examples/03-nginx-deployment-rolling.yaml
kubectl set image deployment/nginx-alpine nginx=nginx:1.29-alpine
kubectl rollout status deployment/nginx-alpine
```

**Exercício 4.2 — Simular deploy quebrado e rollback**

```bash
# Faça deploy de uma imagem que não existe
kubectl set image deployment/nginx-alpine nginx=nginx:versao-inexistente

# Observe o que acontece (novos pods ficam em ImagePullBackOff)
kubectl get pods -w

# O Deployment PARA de atualizar (maxUnavailable=0 te protege!)
kubectl rollout status deployment/nginx-alpine

# Execute o rollback
kubectl rollout undo deployment/nginx-alpine

# Confirme que voltou ao normal
kubectl get pods -l app=nginx
```

**🔴 Desafio 4.3 — Canary manual com nginx**

Configure uma estratégia "canary" manual usando o nginx-alpine:
- Crie `nginx-stable` com 9 réplicas da imagem `nginx:1.28-alpine`
- Crie `nginx-canary` com 1 réplica da imagem `nginx:1.29-alpine`
- Ambos devem ter o label `app=nginx` (para um Service poder rotear para ambos)
- Verifique que existem 10 pods com `kubectl get pods -l app=nginx`
- Pesquise: como a Gateway API resolve isso de forma nativa com `weight`?

<details>
<summary>💡 Precisa de ajuda? Clique aqui para ver a solução</summary>

```yaml
# nginx-canary-manual.yaml
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx-stable
  labels:
    app: nginx
    track: stable
spec:
  replicas: 9
  selector:
    matchLabels:
      app: nginx
      track: stable
  template:
    metadata:
      labels:
        app: nginx
        track: stable
    spec:
      containers:
      - name: nginx
        image: nginx:1.28-alpine
        ports:
        - containerPort: 80
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx-canary
  labels:
    app: nginx
    track: canary
spec:
  replicas: 1
  selector:
    matchLabels:
      app: nginx
      track: canary
  template:
    metadata:
      labels:
        app: nginx
        track: canary
    spec:
      containers:
      - name: nginx
        image: nginx:1.29-alpine
        ports:
        - containerPort: 80
---
apiVersion: v1
kind: Service
metadata:
  name: nginx-canary-svc
spec:
  selector:
    app: nginx  # Seleciona AMBOS os deployments
  ports:
  - port: 80
    targetPort: 80
```

```bash
# Aplicar e verificar
kubectl apply -f nginx-canary-manual.yaml
kubectl get pods -l app=nginx
kubectl get pods -l app=nginx --show-labels

# Verificar distribuição de tráfego (90% stable, 10% canary)
for i in $(seq 1 20); do
  kubectl run test-$i --image=curlimages/curl:8.6.0 --rm --restart=Never \
    -- curl -s http://nginx-canary-svc | grep nginx
done
```

**Gateway API com weight nativo:**
```yaml
# Com HTTPRoute, você controla o peso exato sem precisar calcular réplicas
apiVersion: gateway.networking.k8s.io/v1
kind: HTTPRoute
metadata:
  name: nginx-canary-route
spec:
  parentRefs:
  - name: nginx-gateway
  rules:
  - backendRefs:
    - name: nginx-stable
      port: 80
      weight: 90
    - name: nginx-canary
      port: 80
      weight: 10
```
</details>

---

## AULA 05 — Health Checks na Prática: Quebrando e Consertando o nginx

### 🎯 Objetivos da Aula
- Configurar liveness e readiness probes no nginx-alpine de forma prática
- Quebrar o nginx intencionalmente e observar o comportamento das probes
- Entender como readiness protege o tráfego durante rolling updates
- Executar rolling update de versão com e sem probe configurada

---

### 📖 Teoria

#### Recap: O que fazem as probes?

```
┌─────────────────────────────────────────────────────────────┐
│  READINESS PROBE                                            │
│  "O pod está pronto para receber tráfego?"                  │
│                                                             │
│  Falha → K8s REMOVE o pod dos endpoints do Service          │
│  (pod continua rodando, mas não recebe tráfego)             │
│                                                             │
│  Impacto no rolling update: K8s só mata o pod antigo        │
│  quando o novo está Ready. Garante zero downtime.           │
├─────────────────────────────────────────────────────────────┤
│  LIVENESS PROBE                                             │
│  "O processo ainda está vivo (não travou)?"                 │
│                                                             │
│  Falha → K8s REINICIA o container                           │
│  (útil para apps que travam sem crashar)                    │
├─────────────────────────────────────────────────────────────┤
│  STARTUP PROBE                                              │
│  "A app ainda está inicializando?"                          │
│                                                             │
│  Enquanto ativa → liveness e readiness ficam suspensos      │
│  Útil para apps que demoram muito para iniciar              │
└─────────────────────────────────────────────────────────────┘
```

#### Rolling Update + Readiness = Zero Downtime

```
Sem readiness probe:
  Pod novo criado → K8s mata pod antigo imediatamente
  → Pode ter instante de tráfego caindo no pod ainda não pronto

Com readiness probe:
  Pod novo criado → K8s aguarda Ready → K8s mata pod antigo
  → Nunca há instante com menos do que replicas-1 pods prontos
```

#### Outros Workloads — Referência Rápida

O nginx-alpine que usamos até aqui é um **Deployment** — o workload mais comum. Para referência:

```
┌─────────────────────────────────────────────────────────────┐
│  STATEFULSET: apps com identidade estável e storage próprio │
│  Exemplos: PostgreSQL, Redis com persistência, Kafka        │
│  Vemos na prática no Módulo 6 (Cable Force + Redis)         │
├─────────────────────────────────────────────────────────────┤
│  DAEMONSET: 1 pod por nó — agentes de infraestrutura        │
│  Exemplos: Fluentd, Prometheus Node Exporter, CNI plugins   │
├─────────────────────────────────────────────────────────────┤
│  JOB / CRONJOB: tarefas que completam e terminam            │
│  Exemplos: migrations de banco, backups, relatórios         │
└─────────────────────────────────────────────────────────────┘
```

---

### 📄 Exemplos YAML

#### nginx-alpine com probes completas — versão base

Este é o arquivo `examples/nginx-com-probes.yaml`:

```yaml
# examples/nginx-com-probes.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx-alpine
  labels:
    app: nginx
    version: alpine
  annotations:
    kubernetes.io/change-cause: "adiciona health checks — liveness + readiness"
spec:
  replicas: 3
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 1
      maxUnavailable: 0
  selector:
    matchLabels:
      app: nginx
      version: alpine
  template:
    metadata:
      labels:
        app: nginx
        version: alpine
    spec:
      containers:
      - name: nginx
        image: nginx:1.28-alpine
        ports:
        - containerPort: 80
          protocol: TCP
        readinessProbe:
          httpGet:
            path: /          # nginx serve / por padrão → probe OK
            port: 80
          initialDelaySeconds: 5
          periodSeconds: 5
          failureThreshold: 3
          successThreshold: 1
        livenessProbe:
          httpGet:
            path: /
            port: 80
          initialDelaySeconds: 10
          periodSeconds: 10
          failureThreshold: 3
```

#### Quebrando a readiness probe — path inexistente

```yaml
# nginx-probe-quebrada.yaml — readiness falha, pod não recebe tráfego
spec:
  containers:
  - name: nginx
    image: nginx:1.28-alpine
    readinessProbe:
      httpGet:
        path: /pagina-que-nao-existe   # nginx retorna 404 → probe falha
        port: 80
      failureThreshold: 1
      periodSeconds: 5
```

#### Quebrando a liveness probe — nginx reinicia

```yaml
# nginx-liveness-quebrada.yaml — liveness falha, container reinicia
spec:
  containers:
  - name: nginx
    image: nginx:1.28-alpine
    livenessProbe:
      exec:
        command:
        - sh
        - -c
        - "exit 1"   # sempre falha → CrashLoopBackOff
      initialDelaySeconds: 5
      periodSeconds: 5
      failureThreshold: 1
```

---

### 🔧 Testando Probes na Prática

```bash
# ──── PASSO 1: aplique o nginx com probes corretas ────
kubectl apply -f examples/nginx-com-probes.yaml
kubectl get pods -w    # Observe: todos ficam Running/Ready

# ──── PASSO 2: observe o estado de readiness ────
kubectl get pods -l app=nginx -o wide    # coluna READY deve ser 1/1
kubectl describe pod <nome-do-pod> | grep -A 15 "Conditions"

# ──── PASSO 3: quebre a readiness probe em tempo real ────
# Execute dentro de um pod (remove o index.html que a probe testa)
kubectl exec deploy/nginx-alpine -- rm /usr/share/nginx/html/index.html

# Observe o pod sair de Ready (mas não reiniciar!)
kubectl get pods -l app=nginx -w

# O Service para de rotear para o pod com probe falhando
kubectl get endpoints nginx-alpine   # IP do pod problemático some

# ──── PASSO 4: conserte a probe ────
kubectl exec deploy/nginx-alpine -- sh -c 'echo "OK" > /usr/share/nginx/html/index.html'
# Pod volta para Ready automaticamente

# ──── PASSO 5: quebre a liveness probe ────
# Observe o comportamento diferente: o pod REINICIA
kubectl apply -f - <<EOF
apiVersion: v1
kind: Pod
metadata:
  name: nginx-liveness-test
spec:
  containers:
  - name: nginx
    image: nginx:1.28-alpine
    livenessProbe:
      exec:
        command: ["sh", "-c", "exit 1"]
      initialDelaySeconds: 5
      periodSeconds: 5
      failureThreshold: 1
EOF

kubectl get pod nginx-liveness-test -w   # Observe os RESTARTs aumentando
kubectl describe pod nginx-liveness-test | grep -A 5 "Liveness"
```

#### Rolling Update protegido por readiness probe

```bash
# ──── Comparação: update SEM readiness probe ────
# Crie deployment sem probe
kubectl apply -f - <<EOF
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx-sem-probe
spec:
  replicas: 3
  selector:
    matchLabels:
      app: nginx-sem-probe
  template:
    metadata:
      labels:
        app: nginx-sem-probe
    spec:
      containers:
      - name: nginx
        image: nginx:1.28-alpine
EOF

# Faça o update para imagem "inexistente" — sem proteção!
kubectl set image deployment/nginx-sem-probe nginx=nginx:versao-quebrada
kubectl get pods -w   # Pods ficam em ImagePullBackOff e o K8s mata os saudáveis!
kubectl rollout status deployment/nginx-sem-probe   # Fica preso

# ──── Comparação: update COM readiness probe ────
kubectl apply -f examples/nginx-com-probes.yaml   # deployment com readiness probe
kubectl set image deployment/nginx-alpine nginx=nginx:versao-quebrada
kubectl get pods -w   # Novo pod fica em ImagePullBackOff mas os 3 antigos sobrevivem!
# maxUnavailable=0 + readiness garante que os pods antigos NÃO são removidos

# Rollback fácil
kubectl rollout undo deployment/nginx-alpine
```

---

### ✅ Exercícios

**Exercício 5.1 — Quebre e conserte a readiness probe**

```bash
# 1. Aplique o nginx-com-probes.yaml e confirme que todos os pods estão Ready
kubectl apply -f examples/nginx-com-probes.yaml
kubectl get pods -l app=nginx

# 2. Remova o arquivo servido pelo nginx em um dos pods
POD=$(kubectl get pods -l app=nginx -o name | head -1)
kubectl exec $POD -- rm /usr/share/nginx/html/index.html

# 3. Observe o pod sair dos endpoints do Service
kubectl get endpoints nginx-alpine -w

# 4. Verifique que o pod NÃO foi reiniciado (apenas removido do Service)
kubectl get pod $POD    # RESTARTS deve permanecer 0

# 5. Restaure e observe o pod voltar aos endpoints
kubectl exec $POD -- sh -c 'echo "OK" > /usr/share/nginx/html/index.html'
```

**Exercício 5.2 — Rolling update com e sem probe**

```bash
# 1. Faça um rolling update do nginx-alpine (com probe) para imagem quebrada
kubectl set image deployment/nginx-alpine nginx=nginx:imagem-que-nao-existe

# 2. Observe: quantos pods antigos sobrevivem? Por quê?
kubectl get pods -l app=nginx -w

# 3. Verifique que o Service ainda tem endpoints (tráfego não caiu)
kubectl get endpoints nginx-alpine

# 4. Execute o rollback
kubectl rollout undo deployment/nginx-alpine
```

**🔴 Desafio 5.3 — Simule um startup lento**

Configure o nginx-alpine com um **startup probe** que simule uma aplicação lenta:
1. Adicione um init container que "dorme" por 15 segundos antes do nginx iniciar
2. Configure startup probe com `failureThreshold: 6` e `periodSeconds: 5` (30s total)
3. Observe que K8s aguarda o startup sem reportar falsa liveness failure
4. Verifique o fluxo: startupProbe → readinessProbe → pod Ready

<details>
<summary>💡 Precisa de ajuda? Clique aqui para ver a solução</summary>

```yaml
# nginx-startup-lento.yaml
apiVersion: v1
kind: Pod
metadata:
  name: nginx-startup-lento
  labels:
    app: nginx
spec:
  initContainers:
  - name: simulador-startup-lento
    image: busybox:1.36
    command:
    - sh
    - -c
    - |
      echo "Simulando inicialização lenta (15s)..."
      sleep 15
      echo "Init container concluído!"
  
  containers:
  - name: nginx
    image: nginx:1.28-alpine
    ports:
    - containerPort: 80
    
    # Startup probe: aguarda até 30s (6 × 5s) para a app iniciar
    startupProbe:
      httpGet:
        path: /
        port: 80
      failureThreshold: 6
      periodSeconds: 5
    
    # Readiness: só começa a ser verificada APÓS o startup probe passar
    readinessProbe:
      httpGet:
        path: /
        port: 80
      initialDelaySeconds: 2
      periodSeconds: 5
    
    # Liveness: também só começa após o startup probe passar
    livenessProbe:
      httpGet:
        path: /
        port: 80
      periodSeconds: 10
```

```bash
# Aplicar e observar o fluxo
kubectl apply -f nginx-startup-lento.yaml

# Terminal 1: watch do status
kubectl get pod nginx-startup-lento -w

# Terminal 2: eventos em tempo real
kubectl get events --watch --field-selector involvedObject.name=nginx-startup-lento

# Verificar as condições do pod
kubectl describe pod nginx-startup-lento | grep -A 15 "Conditions"

# Observe a sequência:
# 1. Init container executa (15s)
# 2. Container principal inicia
# 3. Startup probe tenta até passar (pode levar alguns ciclos)
# 4. Readiness probe assume e pod fica Ready
```
</details>

---

# 🟦 MÓDULO 2 — NETWORKING

---

## AULA 06 — Services e DNS Interno

### 🎯 Objetivos da Aula
- Acessar o nginx-alpine localmente via `kubectl port-forward` (antes de qualquer Service)
- Entender o problema que Services resolvem
- Criar Services dos tipos ClusterIP, NodePort e LoadBalancer
- Usar DNS interno para comunicação entre serviços

---

### 📖 Antes do Service: port-forward

Antes de falar em Service, precisamos entender como acessar um pod **sem expô-lo**. O `kubectl port-forward` cria um túnel seguro do seu terminal até o pod — sem criar nenhum recurso no cluster.

```
Seu terminal ──── kubectl port-forward ────► Pod nginx-alpine:80
localhost:8080                               (túnel temporário)
```

```bash
# Acesse o nginx-alpine que criamos na aula anterior
kubectl apply -f examples/02-nginx-deployment.yaml

# Port-forward direto para o Deployment (escolhe um pod aleatório)
kubectl port-forward deployment/nginx-alpine 8080:80

# Em outro terminal:
curl http://localhost:8080
# → resposta do nginx!

# Também funciona para um pod específico:
POD=$(kubectl get pods -l app=nginx -o name | head -1)
kubectl port-forward $POD 8080:80

# E para um Service (quando existir):
kubectl port-forward service/nginx-alpine 8080:80
```

**Quando usar port-forward:**
- Debug e inspeção local sem alterar o cluster
- Testar uma nova versão antes de expor
- Acessar serviços internos (banco de dados, métricas) sem NodePort/LoadBalancer

**Limitação:** o túnel cai quando você fecha o terminal. Para acesso permanente, precisamos de um Service.

---

### 📖 Teoria

#### O Problema sem Services

Pods têm IPs dinâmicos. Cada vez que um pod é recriado, ele ganha um IP diferente. Você não pode codificar IPs de pods.

```
App A quer falar com App B:
- Pod B tem IP 10.0.0.5
- Pod B morre, novo pod nasce com IP 10.0.0.87
- App A ainda tenta 10.0.0.5 → falha!
```

#### Services — A Solução

Service é um endpoint estável (IP + DNS) que distribui tráfego para um conjunto de Pods via Labels.

```
App A → Service B (IP estável: 10.96.0.100) → [Pod B1, Pod B2, Pod B3]
                                               └ Load balancing automático!
```

#### Tipos de Service

```
┌─────────────────────────────────────────────────────────────┐
│ ClusterIP (padrão)                                          │
│ → Acessível APENAS dentro do cluster                        │
│ → IP virtual interno atribuído automaticamente              │
│ → Use para: comunicação interna entre microserviços         │
│                                                             │
│ App A (pod) → ClusterIP → [Pod B1, Pod B2]                  │
└─────────────────────────────────────────────────────────────┘
┌─────────────────────────────────────────────────────────────┐
│ NodePort                                                    │
│ → Expõe serviço em uma porta de CADA NÓ (30000-32767)       │
│ → Qualquer IP de nó + porta acessa o serviço                │
│ → Use para: desenvolvimento, debug, clusters on-prem simples│
│                                                             │
│ Internet → NodeIP:NodePort → Service → [Pods]               │
└─────────────────────────────────────────────────────────────┘
┌─────────────────────────────────────────────────────────────┐
│ LoadBalancer                                                │
│ → Cria load balancer externo (AWS ELB, GCP LB, Azure LB)    │
│ → IP público provisionado automaticamente                   │
│ → Use para: exposição em cloud (produção)                   │
│                                                             │
│ Internet → LB IP → NodePort → Service → [Pods]              │
└─────────────────────────────────────────────────────────────┘
┌─────────────────────────────────────────────────────────────┐
│ Headless (clusterIP: None)                                  │
│ → Sem IP virtual — DNS retorna IPs diretos dos pods         │
│ → Use para: StatefulSets, service discovery direto          │
└─────────────────────────────────────────────────────────────┘
```

#### DNS Interno — Como Funciona

Kubernetes tem um servidor DNS interno (CoreDNS) que resolve nomes de Services automaticamente.

**Formato FQDN:**
```
<service-name>.<namespace>.svc.cluster.local
```

**Exemplos:**
```bash
# Dentro do mesmo namespace: só o nome do serviço
curl http://nginx-alpine

# Namespace diferente: nome + namespace
curl http://nginx-alpine.producao

# FQDN completo (sempre funciona)
curl http://nginx-alpine.producao.svc.cluster.local

# Com porta não-padrão
curl http://nginx-alpine.producao:80/health
```

---

### 📄 Exemplos YAML

#### ClusterIP — expondo o nginx-alpine internamente

Este é o arquivo `examples/04-nginx-service.yaml`. Ele conecta ao Deployment criado na aula anterior:

```yaml
# examples/04-nginx-service.yaml
apiVersion: v1
kind: Service
metadata:
  name: nginx-alpine
  labels:
    app: nginx
    version: alpine
spec:
  type: ClusterIP          # Padrão — acessível apenas dentro do cluster
  selector:
    app: nginx             # ⚠️ Deve bater com os labels do Deployment!
    version: alpine
  ports:
  - name: http
    port: 80               # Porta do Service (o que outros serviços usam)
    targetPort: 80         # Porta do container nginx
    protocol: TCP
```

#### NodePort — acesso externo simples

Este é o arquivo `examples/05-nginx-service-nodeport.yaml`:

```yaml
# examples/05-nginx-service-nodeport.yaml
apiVersion: v1
kind: Service
metadata:
  name: nginx-alpine-nodeport
  labels:
    app: nginx
    version: alpine
spec:
  type: NodePort
  selector:
    app: nginx
    version: alpine
  ports:
  - name: http
    port: 80
    targetPort: 80
    nodePort: 30080        # Porta no nó (30000-32767). Se omitir, K8s escolhe
    protocol: TCP
```

#### LoadBalancer — cloud production

```yaml
# service-loadbalancer.yaml
apiVersion: v1
kind: Service
metadata:
  name: nginx-alpine-lb
  annotations:
    # Anotações específicas por cloud provider:
    service.beta.kubernetes.io/aws-load-balancer-type: "external"
    service.beta.kubernetes.io/aws-load-balancer-scheme: "internet-facing"
spec:
  type: LoadBalancer
  selector:
    app: nginx
    version: alpine
  ports:
  - port: 80
    targetPort: 80
```

---

### 🔧 Comandos para Services

```bash
# ──── CRIAR A PARTIR DOS ARQUIVOS DE EXEMPLO ────
kubectl apply -f examples/02-nginx-deployment.yaml  # garante que o Deployment existe
kubectl apply -f examples/04-nginx-service.yaml     # ClusterIP
kubectl apply -f examples/05-nginx-service-nodeport.yaml  # NodePort

kubectl get services                          # Lista todos os services
kubectl get svc                               # Abreviação
kubectl get svc -o wide                       # Com seletores e endpoints

# ──── INSPECIONAR ────
kubectl describe service nginx-alpine
kubectl get endpoints nginx-alpine            # Ver IPs dos pods selecionados

# ──── TESTAR CONECTIVIDADE VIA DNS INTERNO ────
# Cria pod temporário para testar DNS e conectividade
kubectl run teste --image=curlimages/curl:8.6.0 --rm -it --restart=Never \
  -- curl http://nginx-alpine

# Testar DNS
kubectl run teste --image=busybox:1.36 --rm -it --restart=Never \
  -- nslookup nginx-alpine

# Port-forward para testar localmente
kubectl port-forward service/nginx-alpine 8080:80
# Acesse: http://localhost:8080

# ──── CRIAR SERVICE IMPERATIVO (debug rápido) ────
kubectl expose deployment nginx-alpine --port=80 --target-port=80 --type=ClusterIP
```

---

### ✅ Exercícios

**Exercício 6.1 — Service com Deployment**

```bash
# 1. Aplique o deployment nginx-alpine (da aula anterior)
kubectl apply -f examples/02-nginx-deployment.yaml

# 2. Aplique o Service ClusterIP
kubectl apply -f examples/04-nginx-service.yaml

# 3. Verifique endpoints — devem aparecer 3 IPs dos pods
kubectl get endpoints nginx-alpine

# 4. Teste a conectividade via DNS interno
kubectl run curl-test --image=curlimages/curl:8.6.0 --rm -it --restart=Never \
  -- curl http://nginx-alpine
```

**Exercício 6.2 — Observe o Load Balancing**

```bash
# O nginx-alpine tem 3 réplicas — cada requisição vai para um pod diferente
# Vamos usar o header X-Hostname para ver qual pod respondeu

# Aplique também o NodePort
kubectl apply -f examples/05-nginx-service-nodeport.yaml

# Faça múltiplas requisições e observe o load balancing
for i in $(seq 1 10); do
  kubectl run test-$i --image=curlimages/curl:8.6.0 --rm --restart=Never \
    -- curl -s -o /dev/null -w "%{http_code}\n" http://nginx-alpine
done

# Acesse via NodePort (sem port-forward!)
kubectl get nodes -o wide  # pegue o IP de um worker
# curl http://<NODE_IP>:30080
```

**🔴 Desafio 6.3**

A partir dos arquivos em `examples/`, construa uma arquitetura com dois serviços nginx:
- `nginx-v1` (3 réplicas de `nginx:1.28-alpine`) com ClusterIP
- `nginx-v2` (1 réplica de `nginx:1.29-alpine`) com NodePort na porta 30081

De dentro de um pod temporário, acesse `nginx-v1` via nome DNS.
Acesse `nginx-v2` via NodePort localmente com `kubectl port-forward`.

<details>
<summary>💡 Precisa de ajuda? Clique aqui para ver a solução</summary>

```yaml
# nginx-dois-servicos.yaml
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx-v1
  labels:
    app: nginx-v1
spec:
  replicas: 3
  selector:
    matchLabels:
      app: nginx-v1
  template:
    metadata:
      labels:
        app: nginx-v1
    spec:
      containers:
      - name: nginx
        image: nginx:1.28-alpine
        ports:
        - containerPort: 80
---
apiVersion: v1
kind: Service
metadata:
  name: nginx-v1
spec:
  type: ClusterIP
  selector:
    app: nginx-v1
  ports:
  - port: 80
    targetPort: 80
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx-v2
  labels:
    app: nginx-v2
spec:
  replicas: 1
  selector:
    matchLabels:
      app: nginx-v2
  template:
    metadata:
      labels:
        app: nginx-v2
    spec:
      containers:
      - name: nginx
        image: nginx:1.29-alpine
        ports:
        - containerPort: 80
---
apiVersion: v1
kind: Service
metadata:
  name: nginx-v2
spec:
  type: NodePort
  selector:
    app: nginx-v2
  ports:
  - port: 80
    targetPort: 80
    nodePort: 30081
```

```bash
# Aplicar
kubectl apply -f nginx-dois-servicos.yaml

# Verificar Services
kubectl get svc nginx-v1 nginx-v2

# Testar nginx-v1 via DNS interno (de dentro do cluster)
kubectl run teste --image=curlimages/curl:8.6.0 --rm -it --restart=Never \
  -- curl http://nginx-v1

# Testar nginx-v2 via NodePort (port-forward para localhost)
kubectl port-forward service/nginx-v2 8081:80
# Em outro terminal:
curl http://localhost:8081
```
</details>

---

## AULA 07 — Gateway API

### 🎯 Objetivos da Aula
- Entender por que a Gateway API substituiu o Ingress
- Configurar GatewayClass, Gateway e HTTPRoute
- Rotear tráfego por path e host
- Usar nip.io para acesso fácil ao cluster local
- Configurar sticky sessions com BackendTrafficPolicy

---

### 📖 Teoria

#### Por que a Gateway API substituiu o Ingress?

O objeto `Ingress` foi marcado como **deprecated** e substituído pela **Gateway API**, que oferece:
- **Mais expressividade:** HTTPRoute, TCPRoute, GRPCRoute, TLSRoute
- **Separação de responsabilidades:** o time de plataforma configura o Gateway; o time de app configura o HTTPRoute
- **Recursos nativos:** timeout, retry, traffic splitting, header manipulation
- **Extensibilidade:** policies por implementação (BackendTrafficPolicy, sticky sessions, etc.)

```
Ingress (deprecated):
  → 1 recurso com tudo misturado
  → Dependia de anotações específicas de cada controller
  → Sem padronização entre implementações

Gateway API:
  → GatewayClass: "Qual controller vai processar?"
  → Gateway:      "Qual porta/protocolo escutar?"
  → HTTPRoute:    "Como rotear o tráfego?"
```

#### Componentes da Gateway API

```
┌──────────────────────────────────────────────────────────┐
│  GatewayClass                                            │
│  → Define o tipo de controller (Envoy, nginx, traefik)   │
│  → Criado pelo administrador do cluster                  │
├──────────────────────────────────────────────────────────┤
│  Gateway                                                 │
│  → Define o listener (porta, protocolo, TLS)             │
│  → Vincula ao GatewayClass                               │
│  → Criado pelo time de plataforma                        │
├──────────────────────────────────────────────────────────┤
│  HTTPRoute / TCPRoute / GRPCRoute                        │
│  → Define as regras de roteamento                        │
│  → "Se path=/api, vai para svc-a"                        │
│  → Criado pelo time de aplicação                         │
└──────────────────────────────────────────────────────────┘
```

#### nip.io — DNS sem editar /etc/hosts

**nip.io** é um serviço de DNS wildcard que resolve qualquer hostname com base no IP embutido no nome:

```
10.0.0.1.nip.io              → 10.0.0.1
app.10.0.0.1.nip.io          → 10.0.0.1
meu-app.127.0.0.1.nip.io     → 127.0.0.1
cableforce.127.0.0.1.nip.io  → 127.0.0.1
```

Para clusters locais (kind), isso elimina a necessidade de editar `/etc/hosts`:

```bash
# Antes (Ingress — precisava editar /etc/hosts):
echo "127.0.0.1 minha-app.local" | sudo tee -a /etc/hosts
curl http://minha-app.local

# Agora (Gateway API + nip.io — sem editar nada):
curl http://minha-app.127.0.0.1.nip.io
```

---

### 🛠️ Instalação do Ambiente (kind + cloud-provider-kind)

O **cloud-provider-kind** é um container Docker que age como cloud provider para clusters kind:
- Instala as CRDs da Gateway API automaticamente
- Fornece IPs reais de LoadBalancer para Services e Gateways (sem precisar de port mappings)
- Cria a GatewayClass `cloud-provider-kind` automaticamente

```bash
# Criar cluster kind multi-node (sem extraPortMappings — o IP vem via LoadBalancer)
# O arquivo examples/kind-gateway.yaml contém a configuração com 1 control-plane + 2 workers
kind create cluster --config examples/kind-gateway.yaml --name gateway-cluster

# Iniciar cloud-provider-kind como container Docker
# (instala CRDs da Gateway API e gerencia LoadBalancer IPs automaticamente)
VERSION="$(basename $(curl -s -L -o /dev/null -w '%{url_effective}' \
  https://github.com/kubernetes-sigs/cloud-provider-kind/releases/latest))"

docker run -d --name cloud-provider-kind --rm --network host \
  -v /var/run/docker.sock:/var/run/docker.sock \
  registry.k8s.io/cloud-provider-kind/cloud-controller-manager:${VERSION}

# Verificar logs — esperar "Starting cloud-provider-kind"
docker logs cloud-provider-kind

# Verificar GatewayClass criada automaticamente
kubectl get gatewayclass
```

> **Por que essa abordagem?** O método anterior (Envoy Gateway via Helm + extraPortMappings) exigia CRDs experimentais e instalação manual de múltiplos componentes. O cloud-provider-kind simplifica o ambiente de desenvolvimento sem perder nenhum conceito da Gateway API.

---

### 📄 Exemplos YAML

#### Gateway — arquivo `examples/08-nginx-gateway-api.yaml`

A GatewayClass `cloud-provider-kind` é criada automaticamente. Você só precisa criar o Gateway e o HTTPRoute:

```yaml
# examples/08-nginx-gateway-api.yaml (trecho)
apiVersion: gateway.networking.k8s.io/v1
kind: Gateway
metadata:
  name: nginx-gateway
  namespace: default
spec:
  gatewayClassName: cloud-provider-kind   # Auto-criada pelo cloud-provider-kind
  listeners:
  - name: http
    protocol: HTTP
    port: 80
```

Após aplicar, o Gateway recebe um IP real do Docker (ex: `172.18.0.3`). Use esse IP com nip.io:

```bash
# Obter o IP do Gateway (disponível após ~30s)
export GATEWAY_IP=$(kubectl get gateway nginx-gateway \
  -o jsonpath='{.status.addresses[0].value}')
echo "Gateway IP: $GATEWAY_IP"
```

#### HTTPRoute para nginx-alpine via nip.io

Este é um exemplo de HTTPRoute (também disponível em `examples/http-route.yaml` com IP fixo para referência):

```yaml
# httproute-nginx.yaml (crie este arquivo substituindo $GATEWAY_IP pelo IP real)
apiVersion: gateway.networking.k8s.io/v1
kind: HTTPRoute
metadata:
  name: nginx-route
  namespace: default
spec:
  parentRefs:
  - name: nginx-gateway        # Referencia o Gateway acima
  hostnames:
  - "nginx.$GATEWAY_IP.nip.io" # nip.io: substitua $GATEWAY_IP pelo IP real
  rules:
  - backendRefs:
    - name: nginx-alpine       # Service do nginx-alpine (examples/04-nginx-service.yaml)
      port: 80
```

#### HTTPRoute por Path — duas versões do nginx

```yaml
# httproute-nginx-paths.yaml
apiVersion: gateway.networking.k8s.io/v1
kind: HTTPRoute
metadata:
  name: nginx-paths-route
  namespace: default
spec:
  parentRefs:
  - name: nginx-gateway
  hostnames:
  - "nginx.$GATEWAY_IP.nip.io"
  rules:
  # /v2 vai para nginx 1.29-alpine (nova versão)
  - matches:
    - path:
        type: PathPrefix
        value: /v2
    backendRefs:
    - name: nginx-v2
      port: 80
  # Todo o resto vai para nginx 1.28-alpine (versão estável)
  - matches:
    - path:
        type: PathPrefix
        value: /
    backendRefs:
    - name: nginx-alpine
      port: 80
```

#### HTTPRoute por Host — virtual hosting com nginx

```yaml
# httproute-nginx-v1.yaml
apiVersion: gateway.networking.k8s.io/v1
kind: HTTPRoute
metadata:
  name: nginx-v1-route
spec:
  parentRefs:
  - name: nginx-gateway
  hostnames:
  - "v1.$GATEWAY_IP.nip.io"
  rules:
  - backendRefs:
    - name: nginx-alpine    # nginx:1.28-alpine
      port: 80
---
# httproute-nginx-v2.yaml
apiVersion: gateway.networking.k8s.io/v1
kind: HTTPRoute
metadata:
  name: nginx-v2-route
spec:
  parentRefs:
  - name: nginx-gateway
  hostnames:
  - "v2.$GATEWAY_IP.nip.io"
  rules:
  - backendRefs:
    - name: nginx-v2        # nginx:1.29-alpine
      port: 80
```

#### Traffic Splitting (Canary) — nginx stable vs canary

```yaml
# httproute-nginx-canary.yaml
apiVersion: gateway.networking.k8s.io/v1
kind: HTTPRoute
metadata:
  name: nginx-canary-route
spec:
  parentRefs:
  - name: nginx-gateway
  hostnames:
  - "nginx.$GATEWAY_IP.nip.io"
  rules:
  - backendRefs:
    - name: nginx-alpine    # stable: nginx:1.28-alpine
      port: 80
      weight: 90            # 90% do tráfego
    - name: nginx-v2        # canary: nginx:1.29-alpine
      port: 80
      weight: 10            # 10% do tráfego
```

---

### 🔧 Comandos para Gateway API

```bash
# ──── APLICAR EXEMPLO COMPLETO ────
kubectl apply -f examples/08-nginx-gateway-api.yaml   # Gateway + HTTPRoute

# ──── OBTER IP DO GATEWAY (aguardar ~30s após apply) ────
export GATEWAY_IP=$(kubectl get gateway nginx-gateway \
  -o jsonpath='{.status.addresses[0].value}')
echo "Gateway IP: $GATEWAY_IP"

# ──── LISTAR RECURSOS ────
kubectl get gatewayclass                 # Deve mostrar 'cloud-provider-kind'
kubectl get gateway
kubectl get httproute
kubectl get httproute -o wide            # Com hostnames e parents

# ──── INSPECIONAR ────
kubectl describe gateway nginx-gateway
kubectl describe httproute nginx-route

# ──── VERIFICAR STATUS DO GATEWAY ────
kubectl get gateway nginx-gateway -o jsonpath='{.status.conditions}'

# ──── TESTAR COM nip.io — sem editar /etc/hosts! ────
curl http://nginx.$GATEWAY_IP.nip.io
curl http://v1.$GATEWAY_IP.nip.io
curl http://v2.$GATEWAY_IP.nip.io

# ──── VER LOGS DO CLOUD-PROVIDER-KIND ────
docker logs cloud-provider-kind
```

---

### ✅ Exercícios

**Exercício 7.1 — nginx-alpine via Gateway API**

```bash
# O nginx-alpine já está rodando do exercício 6. Aplique o arquivo de Gateway API:
kubectl apply -f examples/08-nginx-gateway-api.yaml

# Verifique o status do Gateway (aguardar coluna ADDRESS ser preenchida)
kubectl get gateway nginx-gateway

# Obter o IP atribuído pelo cloud-provider-kind
export GATEWAY_IP=$(kubectl get gateway nginx-gateway \
  -o jsonpath='{.status.addresses[0].value}')
echo "Acesse: http://nginx.$GATEWAY_IP.nip.io"

kubectl get httproute nginx-alpine-route

# Acesse via nip.io — sem editar /etc/hosts!
curl http://nginx.$GATEWAY_IP.nip.io
```

> `examples/08-nginx-gateway-api.yaml` contém Gateway + HTTPRoute para o nginx-alpine. Compare com os exercícios anteriores — agora chegamos ao tráfego externo sem NodePort, sem port mappings no host!

**Exercício 7.2 — Virtual Hosting com nip.io**

Crie HTTPRoutes para duas "versões" do nginx:

```bash
# Obter o IP do Gateway (se ainda não tiver exportado)
export GATEWAY_IP=$(kubectl get gateway nginx-gateway \
  -o jsonpath='{.status.addresses[0].value}')

# Deployment v1 (já existe: nginx-alpine)
# Deployment v2 (nova):
kubectl create deployment nginx-v2 --image=nginx:1.29-alpine
kubectl expose deployment nginx-v2 --port=80

# Crie HTTPRoutes com hostnames diferentes:
# v1.$GATEWAY_IP.nip.io → nginx-alpine
# v2.$GATEWAY_IP.nip.io → nginx-v2
```

Teste com curl sem editar `/etc/hosts`:
```bash
curl http://v1.$GATEWAY_IP.nip.io   # deve responder com nginx:1.28-alpine
curl http://v2.$GATEWAY_IP.nip.io   # deve responder com nginx:1.29-alpine
```

**🔴 Desafio 7.3 — Traffic Splitting (Canary)**

Configure um HTTPRoute que distribua o tráfego entre as duas versões nginx:
- 90% para `nginx-alpine` (1.28-alpine — stable)
- 10% para `nginx-v2` (1.29-alpine — canary)

Faça 20 requisições e observe a distribuição:

```bash
for i in $(seq 1 20); do
  curl -s -o /dev/null -w "%{http_code}\n" http://nginx.$GATEWAY_IP.nip.io/
done
```

> Dica: use o campo `weight` no `backendRefs` do HTTPRoute.

<details>
<summary>💡 Precisa de ajuda? Clique aqui para ver a solução</summary>

```yaml
# httproute-canary.yaml
apiVersion: gateway.networking.k8s.io/v1
kind: HTTPRoute
metadata:
  name: nginx-canary-route
  namespace: default
spec:
  parentRefs:
  - name: nginx-gateway
  hostnames:
  - "nginx.$GATEWAY_IP.nip.io"  # Substitua $GATEWAY_IP pelo IP real
  rules:
  - backendRefs:
    - name: nginx-alpine  # stable: nginx:1.28-alpine
      port: 80
      weight: 90          # 90% do tráfego
    - name: nginx-v2      # canary: nginx:1.29-alpine
      port: 80
      weight: 10          # 10% do tráfego
```

```bash
# Obter o IP do Gateway
export GATEWAY_IP=$(kubectl get gateway nginx-gateway \
  -o jsonpath='{.status.addresses[0].value}')

# Criar o nginx-v2 se ainda não existir
kubectl create deployment nginx-v2 --image=nginx:1.29-alpine
kubectl expose deployment nginx-v2 --port=80

# Aplicar o HTTPRoute (substitua $GATEWAY_IP no YAML antes)
kubectl apply -f httproute-canary.yaml

# Verificar o HTTPRoute
kubectl get httproute nginx-canary-route
kubectl describe httproute nginx-canary-route

# Testar a distribuição (espere ~18 requisições para stable, ~2 para canary)
for i in $(seq 1 20); do
  curl -s http://nginx.$GATEWAY_IP.nip.io/ | grep -o "nginx/[0-9.]*"
done | sort | uniq -c

# Resultado esperado:
#  18 nginx/1.28.0  (stable - 90%)
#   2 nginx/1.29.0  (canary - 10%)
```
</details>

---


---

# 🟦 MÓDULO 3 — CONFIGURAÇÃO

---

## AULA 08 — ConfigMaps na Prática

### 🎯 Objetivos da Aula
- Criar ConfigMaps de diversas formas
- Consumir ConfigMaps via env vars e volumes
- Entender as limitações e o padrão hot-reload

---

### 📖 Teoria

#### O que é ConfigMap?

ConfigMap armazena dados de configuração não-sensíveis como pares chave-valor. Separa a configuração do código da aplicação, permitindo o mesmo artefato (imagem Docker) rodar em diferentes ambientes apenas trocando o ConfigMap.

```
Sem ConfigMap:
  image: nginx:1.28-alpine (com config hard-coded) → Precisa de imagem diferente por ambiente!

Com ConfigMap:
  image: nginx:1.28-alpine + ConfigMap(nginx.conf=prod) → Produção
  image: nginx:1.28-alpine + ConfigMap(nginx.conf=staging) → Staging
```

#### Formas de Criar ConfigMaps

```bash
# 1. A partir de literais
kubectl create configmap meu-config \
  --from-literal=DATABASE_HOST=postgres \
  --from-literal=LOG_LEVEL=info

# 2. A partir de arquivo
kubectl create configmap nginx-config \
  --from-file=nginx.conf           # chave = nome do arquivo
  --from-file=app.conf=./custom.conf  # chave customizada

# 3. A partir de diretório (cria uma chave por arquivo)
kubectl create configmap configs-dir \
  --from-file=./configs/

# 4. A partir de arquivo .env
kubectl create configmap app-env \
  --from-env-file=.env             # cada linha KEY=VALUE vira uma chave
```

#### Como Consumir ConfigMaps

**Via variáveis de ambiente** → Valor disponível no start do container. Mudanças no ConfigMap requerem restart do pod.

**Via volumes** → Arquivo montado no container. Mudanças no ConfigMap são refletidas automaticamente (em ~2 minutos). Ideal para configurações que mudam.

---

### 📄 Exemplos YAML

#### ConfigMap para nginx — personalizando comportamento via configuração

Este é o arquivo `examples/06-nginx-configmap.yaml`. Ele customiza o nginx sem recriar a imagem:

```yaml
# examples/06-nginx-configmap.yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: nginx-config
  labels:
    app: nginx
    version: alpine
data:
  # Arquivo de configuração do nginx (montado como volume)
  default.conf: |
    server {
        listen 80;
        server_name _;

        location / {
            root /usr/share/nginx/html;
            index index.html;
            add_header X-App-Version "alpine";
            add_header X-Kubernetes "na-pratica";
        }

        location /health {
            return 200 'OK';
            add_header Content-Type text/plain;
        }
    }

  # Página HTML customizada (montada como volume)
  index.html: |
    <!DOCTYPE html>
    <html lang="pt-BR">
    <head><meta charset="UTF-8"><title>nginx-alpine</title></head>
    <body>
      <h1>nginx:1.28-alpine</h1>
      <p>Kubernetes na Prática — configurado via ConfigMap</p>
    </body>
    </html>
```

#### Deployment usando o ConfigMap via volume

Este é o arquivo `examples/07-nginx-deployment-configmap.yaml`. Ele é a evolução do `03-nginx-deployment-rolling.yaml` com ConfigMap montado:

```yaml
# examples/07-nginx-deployment-configmap.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx-alpine
  labels:
    app: nginx
    version: alpine
  annotations:
    kubernetes.io/change-cause: "adiciona ConfigMap com nginx.conf e index.html"
spec:
  replicas: 3
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 1
      maxUnavailable: 0
  selector:
    matchLabels:
      app: nginx
      version: alpine
  template:
    metadata:
      labels:
        app: nginx
        version: alpine
    spec:
      containers:
      - name: nginx
        image: nginx:1.28-alpine
        ports:
        - containerPort: 80
          protocol: TCP
        resources:
          requests:
            memory: "32Mi"
            cpu: "50m"
          limits:
            memory: "64Mi"
            cpu: "100m"
        readinessProbe:
          httpGet:
            path: /health
            port: 80
          initialDelaySeconds: 5
          periodSeconds: 5
        livenessProbe:
          httpGet:
            path: /health
            port: 80
          periodSeconds: 10
          failureThreshold: 3
        volumeMounts:
        - name: nginx-config
          mountPath: /etc/nginx/conf.d/default.conf
          subPath: default.conf   # ← subPath para arquivo único (não sobrescreve o diretório)
        - name: nginx-config
          mountPath: /usr/share/nginx/html/index.html
          subPath: index.html
      volumes:
      - name: nginx-config
        configMap:
          name: nginx-config      # ← referencia o ConfigMap criado acima
```

> **Por que volume e não env var?** Arquivos de configuração do nginx (`nginx.conf`, `index.html`) precisam ser montados como arquivos. Env vars servem para pares chave-valor simples como `LOG_LEVEL=debug`.

#### Consumindo ConfigMap via variáveis de ambiente

Este é o arquivo `examples/configmap-envvars.yaml`:

```yaml
# examples/configmap-envvars.yaml — para configs de aplicação (não arquivos)
apiVersion: v1
kind: ConfigMap
metadata:
  name: app-env-config
data:
  LOG_LEVEL: "info"
  ENVIRONMENT: "production"
  APP_PORT: "80"
---
apiVersion: v1
kind: Pod
metadata:
  name: nginx-com-envvars
spec:
  containers:
    - name: nginx
      image: nginx:1.28-alpine

      # Opção 1: variável específica
      env:
        - name: LOG_LEVEL
          valueFrom:
            configMapKeyRef:
              name: app-env-config
              key: LOG_LEVEL

      # Opção 2: importar TODAS as chaves (cuidado com conflitos de nome!)
      envFrom:
        - configMapRef:
            name: app-env-config
          prefix: "APP_"  # → APP_LOG_LEVEL, APP_ENVIRONMENT, APP_APP_PORT
```

---

### 🔧 Comandos para ConfigMaps

```bash
# ──── CRUD ────
kubectl get configmaps
kubectl get cm                                    # Abreviação
kubectl describe cm app-config
kubectl get cm app-config -o yaml                 # Ver YAML completo

# ──── EDITAR ────
kubectl edit cm app-config                        # Editor interativo
kubectl patch cm app-config --patch '{"data":{"LOG_LEVEL":"debug"}}'

# ──── CRIAR A PARTIR DE ARQUIVO .env ────
echo -e "KEY1=valor1\nKEY2=valor2" > .env
kubectl create cm de-env --from-env-file=.env
kubectl get cm de-env -o yaml

# ──── VERIFICAR SE POD RECEBEU A CONFIG ────
kubectl exec meu-pod -- env | grep APP_           # Env vars
kubectl exec meu-pod -- cat /app/config/app.properties  # Volume
```

---

### ✅ Exercícios

**Exercício 8.1 — ConfigMap como env vars**

```bash
# Crie um ConfigMap
kubectl create configmap env-config \
  --from-literal=APP_NAME="Meu App" \
  --from-literal=APP_ENV=development \
  --from-literal=APP_PORT=8080

# Crie um pod que imprime as variáveis
kubectl run env-test \
  --image=busybox:1.36 \
  --restart=Never \
  --env-from='configmap/env-config' \
  -- sh -c 'env | grep APP_'
```

**Exercício 8.2 — nginx com ConfigMap**

```bash
# 1. Aplique o ConfigMap
kubectl apply -f examples/06-nginx-configmap.yaml

# 2. Aplique o Deployment que usa o ConfigMap
kubectl apply -f examples/07-nginx-deployment-configmap.yaml

# 3. Verifique que o nginx usa a configuração do ConfigMap
kubectl exec deploy/nginx-alpine -- nginx -T | grep -A 10 "location /health"

# 4. Teste o endpoint /health
kubectl port-forward service/nginx-alpine 8080:80
curl http://localhost:8080/health   # deve retornar "OK"
curl http://localhost:8080/         # deve retornar a página HTML customizada
```

**🔴 Desafio 8.3 — Hot Reload**

1. Aplique o `examples/06-nginx-configmap.yaml`
2. Mude o `index.html` do ConfigMap — altere o título para "nginx-alpine v2"
3. Aplique o ConfigMap atualizado: `kubectl apply -f examples/06-nginx-configmap.yaml`
4. Aguarde ~1-2 minutos e verifique que a página HTML mudou **sem restart do pod**

```bash
# Monitore o arquivo dentro do pod
kubectl exec deploy/nginx-alpine -- cat /usr/share/nginx/html/index.html
```

**Dica:** A atualização via volume leva ~1-2 minutos. Por que via env var não funciona igual?

<details>
<summary>💡 Precisa de ajuda? Clique aqui para ver a solução</summary>

```bash
# 1. Aplicar o ConfigMap e Deployment originais
kubectl apply -f examples/06-nginx-configmap.yaml
kubectl apply -f examples/07-nginx-deployment-configmap.yaml
kubectl rollout status deployment/nginx-alpine

# 2. Verificar o conteúdo inicial
kubectl exec deploy/nginx-alpine -- cat /usr/share/nginx/html/index.html

# 3. Editar o ConfigMap (alterar o título)
kubectl edit configmap nginx-config
# Ou criar uma versão modificada:
cat > nginx-configmap-v2.yaml <<EOF
apiVersion: v1
kind: ConfigMap
metadata:
  name: nginx-config
  labels:
    app: nginx
    version: alpine
data:
  default.conf: |
    server {
        listen 80;
        server_name _;
        location / {
            root /usr/share/nginx/html;
            index index.html;
            add_header X-App-Version "alpine-v2";
        }
        location /health {
            return 200 'OK';
            add_header Content-Type text/plain;
        }
    }
  index.html: |
    <!DOCTYPE html>
    <html lang="pt-BR">
    <head><meta charset="UTF-8"><title>nginx-alpine v2</title></head>
    <body>
      <h1>nginx:1.28-alpine v2</h1>
      <p>Kubernetes na Prática — ConfigMap atualizado via hot reload!</p>
    </body>
    </html>
EOF

kubectl apply -f nginx-configmap-v2.yaml

# 4. Aguardar a propagação (~60-120s)
# O kubelet sincroniza volumes de ConfigMap periodicamente
sleep 90

# 5. Verificar a mudança SEM restart do pod
kubectl exec deploy/nginx-alpine -- cat /usr/share/nginx/html/index.html
# Deve mostrar "nginx-alpine v2"

# 6. Confirmar que o pod NÃO foi reiniciado
kubectl get pods -l app=nginx
# RESTARTS deve permanecer 0

# 7. Testar via browser
kubectl port-forward service/nginx-alpine 8080:80
curl http://localhost:8080/
```

**Por que env vars não funcionam igual?**

Variáveis de ambiente são injetadas no processo no momento do start do container. Uma vez que o processo está rodando, as env vars são imutáveis. Para atualizar env vars de um ConfigMap, é necessário reiniciar o pod.

Volumes montados de ConfigMaps são gerenciados pelo kubelet via symlinks. Quando o ConfigMap é atualizado, o kubelet atualiza o symlink e o conteúdo do arquivo muda automaticamente — sem restart do container.

**Limitação:** a aplicação precisa reler o arquivo para ver a mudança. O nginx não recarrega automaticamente — você precisaria de um sidecar que detecta mudanças e executa `nginx -s reload`.
</details>

---

## AULA 09 — Secrets de Forma Segura

### 🎯 Objetivos da Aula
- Criar e usar Secrets corretamente
- Entender as limitações e riscos do base64
- Conhecer abordagens para gestão segura de Secrets

---

### 📖 Teoria

#### O que é um Secret?

Secret é similar ao ConfigMap, mas para dados sensíveis: senhas, tokens, certificados, chaves SSH.

**Diferenças importantes do ConfigMap:**
- Valores são armazenados em base64 (não é criptografia! É encoding)
- Podem ser configurados para encriptação em repouso (encryption at rest)
- RBAC pode restringir acesso por namespace
- Não aparecem em logs do kubectl (exceto se `--verbose`)

#### Base64 ≠ Segurança

```bash
echo "minha-senha-secreta" | base64
# bWluaGEtc2VuaGEtc2VjcmV0YQo=

echo "bWluaGEtc2VuaGEtc2VjcmV0YQo=" | base64 -d
# minha-senha-secreta
```

**Base64 é reversível por qualquer pessoa com acesso ao etcd ou ao YAML.**

#### Tipos de Secret

| Tipo | Uso |
|------|-----|
| `Opaque` | Uso geral (padrão) |
| `kubernetes.io/dockerconfigjson` | Credenciais de registry Docker |
| `kubernetes.io/tls` | Certificado TLS (cert + key) |
| `kubernetes.io/service-account-token` | Token de ServiceAccount |
| `kubernetes.io/basic-auth` | Usuário e senha |
| `kubernetes.io/ssh-auth` | Chave SSH |

#### Abordagens para Secrets Seguros

```
Nível 1 (mínimo): Secret K8s + RBAC restritivo
Nível 2 (recomendado): Secret K8s + encryption at rest no etcd
Nível 3 (produção): External Secrets Operator + Vault/AWS Secrets Manager/GCP Secret Manager
```

---

### 📄 Exemplos YAML

#### Secret Opaque

```yaml
# secret-opaque.yaml
apiVersion: v1
kind: Secret
metadata:
  name: app-secrets
  namespace: default
type: Opaque
# ⚠️ Valores devem ser base64 encoded no YAML
# echo -n "valor" | base64  (use -n para evitar newline)
data:
  database-password: bWluaGEtc2VuaGEtc2VjcmV0YQ==
  api-key: c3VwZXItc2VjcmV0LWtleS0xMjM=
  jwt-secret: bXlKV1RzZWNyZXRLZXkxMjM0NTY3ODk=

# Alternativa: stringData (você escreve o valor plain text, K8s faz base64)
# NÃO é recomendado commitar no Git!
stringData:
  redis-url: "redis://:senha@redis:6379/0"
```

#### Secret para Registry Docker

```bash
# Criar secret para pull de imagem privada
kubectl create secret docker-registry meu-registry \
  --docker-server=registry.exemplo.com \
  --docker-username=meu-usuario \
  --docker-password=minha-senha \
  --docker-email=meu@email.com
```

```yaml
# Usar o secret no pod
spec:
  imagePullSecrets:
    - name: meu-registry
  containers:
    - name: app
      image: registry.exemplo.com/minha-app:1.0
```

#### Consumindo Secrets no nginx-alpine

O fluxo correto é: **gerar o base64 → escrever o manifesto → aplicar o Secret → aplicar o Deployment**.

```bash
# Passo 1: gerar os valores em base64 (-n evita incluir o newline no encoding)
echo -n "admin"   | base64   # → YWRtaW4=
echo -n "s3cr3t!" | base64   # → czNjcjN0IQ==
```

```yaml
# examples/10-nginx-secrets.yaml
# Passo 2: Secret declarado via manifesto com valores base64
apiVersion: v1
kind: Secret
metadata:
  name: nginx-secrets
  namespace: default
type: Opaque
data:
  upstream-user: YWRtaW4=         # admin
  upstream-password: czNjcjN0IQ== # s3cr3t!
```

```yaml
# examples/11-nginx-deployment-secrets.yaml
# Passo 3: Deployment que consome o Secret de duas formas
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx-com-secrets
  namespace: default
spec:
  replicas: 1
  selector:
    matchLabels:
      app: nginx-com-secrets
  template:
    metadata:
      labels:
        app: nginx-com-secrets
    spec:
      containers:
        - name: nginx
          image: nginx:1.28-alpine

          # Via env vars individuais (princípio de menor privilégio:
          # o container recebe só as chaves que precisa)
          env:
            - name: UPSTREAM_USER
              valueFrom:
                secretKeyRef:
                  name: nginx-secrets
                  key: upstream-user
                  optional: false   # Deployment não sobe se Secret não existir

            - name: UPSTREAM_PASSWORD
              valueFrom:
                secretKeyRef:
                  name: nginx-secrets
                  key: upstream-password

          # Via volume — cada chave do Secret vira um arquivo separado
          # Útil para certificados TLS, arquivos .htpasswd, etc.
          volumeMounts:
            - name: secrets-vol
              mountPath: /etc/nginx/secrets
              readOnly: true

      volumes:
        - name: secrets-vol
          secret:
            secretName: nginx-secrets
            defaultMode: 0400   # Permissão restrita: apenas leitura pelo owner
```

```bash
# Passo 4: aplicar na ordem correta (Secret antes do Deployment)
kubectl apply -f examples/10-nginx-secrets.yaml
kubectl apply -f examples/11-nginx-deployment-secrets.yaml
```

> **Por que `echo -n`?** Sem o `-n`, o `echo` inclui um newline (`\n`) no final da string antes de encodar. O base64 resultante seria diferente e a senha chegaria com um caractere extra no container.

> **Alternativa all-in-one:** O arquivo `examples/nginx-com-secrets.yaml` combina o Secret e o Deployment em um único manifesto. Use-o se preferir aplicar tudo de uma vez: `kubectl apply -f examples/nginx-com-secrets.yaml`

#### External Secrets Operator (Padrão para Produção)

```yaml
# external-secret.yaml
# Instale o External Secrets Operator primeiro:
# helm install external-secrets external-secrets/external-secrets -n external-secrets --create-namespace

apiVersion: external-secrets.io/v1beta1
kind: ExternalSecret
metadata:
  name: app-secrets-externos
spec:
  refreshInterval: 1h        # Sincroniza a cada hora

  secretStoreRef:
    name: aws-secretsmanager  # SecretStore configurado
    kind: ClusterSecretStore

  target:
    name: app-secrets         # Nome do Secret K8s que será criado
    creationPolicy: Owner

  data:
    - secretKey: database-password
      remoteRef:
        key: /producao/app/database
        property: password

    - secretKey: api-key
      remoteRef:
        key: /producao/app/api
        property: key
```

---

### 🔧 Comandos para Secrets

```bash
# ──── CRIAR ────
kubectl create secret generic app-secrets \
  --from-literal=password=minha-senha \
  --from-literal=api-key=minha-key

kubectl create secret generic tls-secret \
  --from-file=tls.crt=./cert.pem \
  --from-file=tls.key=./key.pem

# ──── LISTAR (valores não aparecem por padrão) ────
kubectl get secrets
kubectl describe secret app-secrets        # Mostra tamanho, não valor

# ──── VER VALOR (decode manual) ────
kubectl get secret app-secrets -o jsonpath='{.data.password}' | base64 -d

# ──── EDITAR (cuidado: valores precisam estar em base64) ────
kubectl edit secret app-secrets

# ──── DELETAR ────
kubectl delete secret app-secrets

# ──── VERIFICAR SE POD RECEBEU ────
kubectl exec meu-pod -- printenv | grep -i password  # NÃO FAÇA EM PRODUÇÃO!
```

---

### ✅ Exercícios

**Exercício 9.1 — Secret via manifesto + Deployment nginx-alpine**

```bash
# 1. Gere os valores base64 para o manifesto
echo -n "admin"       | base64   # upstream-user
echo -n "s3nh@Segur@!" | base64  # upstream-password

# 2. Aplique o Secret declarado em YAML
kubectl apply -f examples/10-nginx-secrets.yaml

# Inspecione: describe mostra tamanho, não o valor
kubectl describe secret nginx-secrets

# Confirme o valor decodificando manualmente
kubectl get secret nginx-secrets \
  -o jsonpath='{.data.upstream-user}' | base64 -d

# 3. Aplique o Deployment que consome o Secret
kubectl apply -f examples/11-nginx-deployment-secrets.yaml

# 4. Aguarde o pod ficar pronto
kubectl rollout status deployment/nginx-com-secrets

# 5. Confirme que as env vars chegaram ao container (apenas em ambiente de estudo!)
kubectl exec deploy/nginx-com-secrets -- printenv | grep UPSTREAM_

# 6. Confirme que os arquivos de volume foram montados
kubectl exec deploy/nginx-com-secrets -- ls -la /etc/nginx/secrets/
kubectl exec deploy/nginx-com-secrets -- cat /etc/nginx/secrets/upstream-user
```

**Exercício 9.2 — imagePullSecret**

Configure um secret para pull de imagem privada:
1. Crie o secret do tipo `docker-registry`
2. Configure um Deployment para usar o `imagePullSecrets`
3. Verifique o evento `Pulling image` nos events do pod

**🔴 Desafio 9.3 — Vault Local (simulado)**

1. Instale o Vault em modo dev no cluster
2. Crie um Secret no Vault
3. Configure o External Secrets Operator para ler do Vault
4. Observe o Secret K8s sendo criado automaticamente

```bash
# Instalação do Vault para estudo
helm repo add hashicorp https://helm.releases.hashicorp.com
helm install vault hashicorp/vault --set server.dev.enabled=true
```

<details>
<summary>💡 Precisa de ajuda? Clique aqui para ver a solução</summary>

```bash
# ════ PASSO 1: Instalar Vault em modo dev ════════════════════════════════
helm repo add hashicorp https://helm.releases.hashicorp.com
helm repo update
helm install vault hashicorp/vault \
  --set server.dev.enabled=true \
  --set server.dev.devRootToken="root"

# Aguardar o pod estar pronto
kubectl wait --for=condition=Ready pod/vault-0 --timeout=120s

# ════ PASSO 2: Criar um Secret no Vault ══════════════════════════════════
# Acessar o Vault via port-forward
kubectl port-forward vault-0 8200:8200 &
export VAULT_ADDR='http://127.0.0.1:8200'
export VAULT_TOKEN='root'

# Criar secret no Vault (via CLI ou exec no pod)
kubectl exec vault-0 -- vault kv put secret/meu-app \
  database-password="senha-super-secreta" \
  api-key="chave-api-123"

# Verificar
kubectl exec vault-0 -- vault kv get secret/meu-app

# ════ PASSO 3: Instalar External Secrets Operator ════════════════════════
helm repo add external-secrets https://charts.external-secrets.io
helm install external-secrets \
  external-secrets/external-secrets \
  -n external-secrets-system \
  --create-namespace

kubectl wait --for=condition=Available deployment/external-secrets \
  -n external-secrets-system --timeout=120s

# ════ PASSO 4: Configurar SecretStore ════════════════════════════════════
kubectl apply -f - <<EOF
apiVersion: external-secrets.io/v1beta1
kind: SecretStore
metadata:
  name: vault-backend
  namespace: default
spec:
  provider:
    vault:
      server: "http://vault.default.svc.cluster.local:8200"
      path: "secret"
      version: "v2"
      auth:
        tokenSecretRef:
          name: vault-token
          key: token
EOF

# Criar o Secret com o token do Vault
kubectl create secret generic vault-token \
  --from-literal=token=root

# ════ PASSO 5: Criar ExternalSecret ══════════════════════════════════════
kubectl apply -f - <<EOF
apiVersion: external-secrets.io/v1beta1
kind: ExternalSecret
metadata:
  name: meu-app-secrets
  namespace: default
spec:
  refreshInterval: 1m
  secretStoreRef:
    name: vault-backend
    kind: SecretStore
  target:
    name: meu-app-secrets-k8s  # Nome do Secret K8s que será criado
    creationPolicy: Owner
  data:
  - secretKey: database-password
    remoteRef:
      key: meu-app
      property: database-password
  - secretKey: api-key
    remoteRef:
      key: meu-app
      property: api-key
EOF

# ════ PASSO 6: Verificar o Secret criado automaticamente ═════════════════
kubectl get externalsecret meu-app-secrets
kubectl get secret meu-app-secrets-k8s

# Decodificar e verificar o conteúdo
kubectl get secret meu-app-secrets-k8s \
  -o jsonpath='{.data.database-password}' | base64 -d
# Deve retornar: senha-super-secreta

# ════ PASSO 7: Testar atualização automática ═════════════════════════════
# Atualizar o secret no Vault
kubectl exec vault-0 -- vault kv put secret/meu-app \
  database-password="nova-senha-123" \
  api-key="chave-api-456"

# Aguardar o refreshInterval (1 minuto)
sleep 65

# Verificar que o Secret K8s foi atualizado automaticamente
kubectl get secret meu-app-secrets-k8s \
  -o jsonpath='{.data.database-password}' | base64 -d
# Deve retornar: nova-senha-123
```

**Conceitos importantes:**

1. **SecretStore:** define COMO conectar ao backend (Vault, AWS Secrets Manager, etc.)
2. **ExternalSecret:** define QUAIS secrets buscar e ONDE criar no K8s
3. **Sincronização automática:** o operator atualiza o Secret K8s periodicamente
4. **Produção:** use autenticação via Kubernetes ServiceAccount, não token hardcoded

**Limpeza:**
```bash
kubectl delete externalsecret meu-app-secrets
kubectl delete secretstore vault-backend
helm uninstall vault
helm uninstall external-secrets -n external-secrets-system
```
</details>

---

## AULA 10 — Resource Requests, Limits e QoS

### 🎯 Objetivos da Aula
- Entender a diferença entre requests e limits
- Configurar resources corretamente para produção
- Usar LimitRange e ResourceQuota
- Entender as classes de QoS

---

### 📖 Teoria

#### Requests vs Limits

```
REQUESTS (Reserva):
→ Garantia de recurso que o Scheduler usa para decidir onde alocar o Pod
→ "Preciso de pelo menos X CPU e Y memória"
→ Sem request = 0 (pod pode ser alocado em nó sem recursos livres)

LIMITS (Teto):
→ Máximo que o container pode usar
→ CPU: container é "throttled" (desacelerado) ao atingir o limit
→ Memory: container é MORTO (OOMKilled) ao ultrapassar o limit
```

**Unidades:**
- **CPU:** `100m` = 0.1 core = 100 millicores. `1` = 1 core.
- **Memória:** `64Mi` = 64 MiB. `1Gi` = 1 GiB. `500M` = 500 MB (evite, use Mi/Gi).

#### QoS Classes

Kubernetes usa as 3 classes de QoS para decidir quais pods matar primeiro quando o nó fica sem memória (Node Pressure):

```
GUARANTEED (melhor proteção)
  → Requests == Limits para CPU E memória
  → Último a ser evictado

BURSTABLE (proteção média)
  → Requests < Limits (pelo menos 1 recurso)
  → Evictado antes do Guaranteed

BEST EFFORT (sem proteção)
  → Sem requests e sem limits definidos
  → Primeiro a ser evictado!
```

**Prática recomendada:** Sempre defina requests e limits. Em produção, configure requests conservadores e limits razoáveis.

#### LimitRange e ResourceQuota

```
LimitRange → Limites padrão e mínimos/máximos por POD no namespace
ResourceQuota → Limites totais de recursos para o NAMESPACE inteiro
```

---

### 📄 Exemplos YAML

#### QoS Classes — referência rápida

As três classes de QoS resultam diretamente de como você define os resources:

```yaml
# QoS: Guaranteed — requests == limits em CPU e memória
# Use em: workloads críticos, latência-sensitivos, banco de dados
resources:
  requests:
    cpu: "100m"
    memory: "64Mi"
  limits:
    cpu: "100m"    # igual ao request → Guaranteed
    memory: "64Mi" # igual ao request → Guaranteed

---
# QoS: Burstable — requests < limits (pelo menos 1 recurso)
# Use em: maioria das aplicações web — padrão recomendado para produção
resources:
  requests:
    cpu: "50m"
    memory: "32Mi"
  limits:
    cpu: "100m"    # 2× o request → Burstable
    memory: "64Mi" # 2× o request → Burstable

---
# QoS: BestEffort — sem requests e sem limits
# Evite em produção: primeiro a ser evictado sob Node Pressure
resources: {}
```

> O `07-nginx-deployment-configmap.yaml` usa requests < limits → QoS **Burstable**, o padrão mais comum em produção.

#### Exemplo completo — `examples/12-nginx-resources.yaml`

Arquivo multi-documento com todos os objetos necessários: Namespace, ResourceQuota, LimitRange e Deployment. Aplique com um único comando:

```bash
kubectl apply -f examples/12-nginx-resources.yaml
```

```yaml
# examples/12-nginx-resources.yaml — Namespace com quota + Deployment com QoS Burstable

# 1. Namespace isolado
apiVersion: v1
kind: Namespace
metadata:
  name: nginx-resources
---
# 2. ResourceQuota — teto total do namespace
apiVersion: v1
kind: ResourceQuota
metadata:
  name: quota-nginx
  namespace: nginx-resources
spec:
  hard:
    requests.cpu: "300m"     # até 3 pods × 100m cada
    requests.memory: "192Mi"
    limits.cpu: "600m"
    limits.memory: "384Mi"
    pods: "10"
    deployments.apps: "5"
---
# 3. LimitRange — valores padrão e faixas por container
apiVersion: v1
kind: LimitRange
metadata:
  name: limites-nginx
  namespace: nginx-resources
spec:
  limits:
    - type: Container
      default:          { cpu: "100m", memory: "64Mi"  }
      defaultRequest:   { cpu: "50m",  memory: "32Mi"  }
      min:              { cpu: "25m",  memory: "16Mi"  }
      max:              { cpu: "500m", memory: "256Mi" }
---
# 4. Deployment — QoS Burstable (requests < limits)
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx-alpine
  namespace: nginx-resources
spec:
  replicas: 2
  selector:
    matchLabels:
      app: nginx-alpine
  template:
    metadata:
      labels:
        app: nginx-alpine
    spec:
      containers:
        - name: nginx
          image: nginx:1.28-alpine
          resources:
            requests:
              cpu: "50m"      # 2 réplicas → 100m CPU da Quota
              memory: "32Mi"  # 2 réplicas → 64Mi memória da Quota
            limits:
              cpu: "100m"     # throttled se ultrapassar
              memory: "64Mi"  # OOMKilled se ultrapassar
```

---

### 🔧 Comandos para Resources

```bash
# ──── MONITORAR USO REAL (requer metrics-server — ver seção abaixo) ────
kubectl top pods                             # CPU e memória dos pods
kubectl top pods -A                          # Todos os namespaces
kubectl top pods --sort-by=memory            # Ordenar por memória
kubectl top nodes                            # CPU e memória dos nós

# ──── VER QUOTAS ────
kubectl describe resourcequota quota-nginx -n nginx-resources
kubectl describe limitrange limites-nginx -n nginx-resources

# ──── VERIFICAR QoS CLASS ────
kubectl get pod meu-pod -o jsonpath='{.status.qosClass}'

# ──── VER EVENTOS DE OOMKilled ────
kubectl describe pod meu-pod | grep -A5 OOMKilled
kubectl get events --field-selector reason=OOMKilling
```

---

### ⚙️ Pré-requisito: Metrics Server

#### O que é o Metrics Server?

O **Metrics Server** é um agregador leve de métricas de uso de recursos que coleta dados de CPU e memória diretamente dos kubelets de cada nó e os expõe via a **Kubernetes Metrics API** (`metrics.k8s.io`).

```
Kubelet (nó 1) ──┐
Kubelet (nó 2) ──┼──→ Metrics Server → Metrics API → kubectl top / HPA
Kubelet (nó 3) ──┘
```

#### Metrics Server é necessário para requests e limits funcionarem?

**Não.** Requests e limits são aplicados pelo kubelet via cgroups — funcionam independentemente de qualquer componente adicional:

```
SEM Metrics Server:
  ✅ Scheduler usa requests para decidir onde alocar o pod
  ✅ Kubelet enforça limits via cgroups (throttle de CPU, OOMKill de memória)
  ✅ QoS class é atribuída corretamente
  ✅ ResourceQuota e LimitRange funcionam
  ❌ kubectl top pods/nodes não funciona
  ❌ HPA baseado em CPU/memória não funciona

COM Metrics Server:
  ✅ Tudo acima, mais:
  ✅ kubectl top pods/nodes
  ✅ HPA baseado em CPU e memória (aula 11)
```

Em resumo: o Metrics Server não faz requests/limits funcionarem — ele torna o consumo real **observável**.

#### Instalação no kind

O kind usa certificados TLS auto-assinados nos kubelets. O Metrics Server, por padrão, rejeita certificados não verificáveis. Por isso é necessário o flag `--kubelet-insecure-tls` no kind:

```bash
# 1. Instalar o Metrics Server
kubectl apply -f https://github.com/kubernetes-sigs/metrics-server/releases/latest/download/components.yaml

# 2. Ajustar para kind: habilitar TLS inseguro (kubelets com cert auto-assinado)
kubectl patch deployment metrics-server -n kube-system \
  --type json \
  -p '[{"op":"add","path":"/spec/template/spec/containers/0/args/-","value":"--kubelet-insecure-tls"}]'

# 3. Aguardar o Metrics Server estar pronto (~30s)
kubectl rollout status deployment/metrics-server -n kube-system

# 4. Verificar — se retornar dados, está funcionando
kubectl top nodes
kubectl top pods -A
```

> **Por que `--kubelet-insecure-tls` só no kind?** Em clusters gerenciados (EKS, GKE, AKS) e em clusters kubeadm com PKI correta, o Metrics Server consegue verificar os certificados dos kubelets normalmente. O flag é específico para ambientes de desenvolvimento com certificados auto-assinados.

---

### ✅ Exercícios

**Exercício 10.1 — Namespace com Quota + Deployment com QoS**

```bash
# 1. Aplicar o exemplo completo (Namespace + Quota + LimitRange + Deployment)
kubectl apply -f examples/12-nginx-resources.yaml

# 2. Verificar a Quota sendo consumida pelas 2 réplicas
kubectl describe resourcequota quota-nginx -n nginx-resources

# 3. Verificar a QoS class dos pods criados (deve ser Burstable)
kubectl get pods -n nginx-resources \
  -o jsonpath='{range .items[*]}{.metadata.name}: {.status.qosClass}{"\n"}{end}'

# 4. Observar o uso REAL de CPU e memória (requer Metrics Server instalado acima)
kubectl top pods -n nginx-resources
# Compare: requests reservados × uso real reportado pelo Metrics Server

# 5. Confirmar que o LimitRange protege contra pods sem resources
# (o LimitRange aplica os defaults automaticamente para pods que não declaram resources)
kubectl run teste --image=nginx:1.28-alpine -n nginx-resources
kubectl get pod teste -n nginx-resources \
  -o jsonpath='{.spec.containers[0].resources}' | jq .
kubectl delete pod teste -n nginx-resources

# 6. Tentar estourar a Quota (3 réplicas × 50m = 150m < 300m — ainda dentro do limite)
kubectl scale deployment nginx-alpine -n nginx-resources --replicas=3
kubectl describe resourcequota quota-nginx -n nginx-resources

# 7. Forçar estouro da Quota (7 réplicas × 50m = 350m > 300m requests.cpu)
kubectl scale deployment nginx-alpine -n nginx-resources --replicas=7
# Observe: alguns pods ficam Pending e o ReplicaSet emite evento de quota exceeded
kubectl get pods -n nginx-resources
kubectl describe replicaset -n nginx-resources | grep -A3 "Warning"

# 8. Limpeza
kubectl delete namespace nginx-resources
```

**🔴 Desafio 10.2**

Configure um namespace `equipe-a` com:
- LimitRange com default de 100m CPU e 128Mi memória
- ResourceQuota máxima de 2 CPUs e 4Gi memória total
- Deployment com 5 réplicas e verifique a Quota sendo consumida
- Tente criar mais pods além da quota e observe o erro no ReplicaSet

<details>
<summary>💡 Precisa de ajuda? Clique aqui para ver a solução</summary>

```yaml
# equipe-a-resources.yaml
---
apiVersion: v1
kind: Namespace
metadata:
  name: equipe-a
---
apiVersion: v1
kind: LimitRange
metadata:
  name: limites-equipe-a
  namespace: equipe-a
spec:
  limits:
  - type: Container
    default:
      cpu: "100m"
      memory: "128Mi"
    defaultRequest:
      cpu: "100m"
      memory: "128Mi"
    min:
      cpu: "10m"
      memory: "16Mi"
    max:
      cpu: "1000m"
      memory: "1Gi"
---
apiVersion: v1
kind: ResourceQuota
metadata:
  name: quota-equipe-a
  namespace: equipe-a
spec:
  hard:
    requests.cpu: "2"        # 2000m total
    requests.memory: "4Gi"
    limits.cpu: "2"
    limits.memory: "4Gi"
    pods: "50"
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx-equipe-a
  namespace: equipe-a
spec:
  replicas: 5
  selector:
    matchLabels:
      app: nginx-equipe-a
  template:
    metadata:
      labels:
        app: nginx-equipe-a
    spec:
      containers:
      - name: nginx
        image: nginx:1.28-alpine
        # LimitRange aplica os defaults automaticamente
        # 5 réplicas × 100m = 500m (dentro da quota de 2000m)
```

```bash
# ════ APLICAR E VERIFICAR ════════════════════════════════════════════════
kubectl apply -f equipe-a-resources.yaml

# Aguardar os pods subirem
kubectl rollout status deployment/nginx-equipe-a -n equipe-a

# Verificar a Quota sendo consumida
kubectl describe resourcequota quota-equipe-a -n equipe-a
# Used: requests.cpu: 500m/2, requests.memory: 640Mi/4Gi

# Verificar que o LimitRange aplicou os defaults
kubectl get pod -n equipe-a -o yaml | grep -A 5 "resources:"

# ════ TENTAR ESTOURAR A QUOTA ════════════════════════════════════════════
# 5 réplicas × 100m = 500m (OK)
# 21 réplicas × 100m = 2100m > 2000m (quota exceeded!)
kubectl scale deployment nginx-equipe-a -n equipe-a --replicas=21

# Observar: alguns pods ficam Pending
kubectl get pods -n equipe-a

# Ver o erro no ReplicaSet
kubectl describe replicaset -n equipe-a | grep -A 5 "Warning"
# Error creating: pods "nginx-equipe-a-xxx" is forbidden: 
# exceeded quota: quota-equipe-a, requested: requests.cpu=100m, 
# used: requests.cpu=2, limited: requests.cpu=2

# Ver eventos do namespace
kubectl get events -n equipe-a --sort-by=.lastTimestamp | tail -10

# ════ VOLTAR PARA DENTRO DA QUOTA ═══════════════════════════════════════
kubectl scale deployment nginx-equipe-a -n equipe-a --replicas=5
kubectl get pods -n equipe-a

# ════ TESTAR CRIAÇÃO DE POD SEM RESOURCES (LimitRange aplica defaults) ══
kubectl run teste -n equipe-a --image=nginx:1.28-alpine
kubectl get pod teste -n equipe-a \
  -o jsonpath='{.spec.containers[0].resources}' | jq .
# Deve mostrar os defaults do LimitRange aplicados automaticamente

# ════ LIMPEZA ════════════════════════════════════════════════════════════
kubectl delete namespace equipe-a
```

**Conceitos importantes:**

1. **LimitRange:** aplica defaults e valida limites por POD/container
2. **ResourceQuota:** limita o TOTAL de recursos do namespace
3. **Ordem de aplicação:** LimitRange aplica defaults → ResourceQuota valida o total
4. **Erro de quota:** pods ficam Pending, ReplicaSet emite evento de erro
</details>

---

# 🟦 MÓDULO 4 — ESCALABILIDADE

---

## AULA 11 — Horizontal Pod Autoscaler (HPA)

### 🎯 Objetivos da Aula
- Entender a relação entre requests/limits e o HPA
- Configurar HPA por CPU para o nginx-alpine
- Ajustar comportamento de scale up/down
- Testar auto-scaling com carga real

---

### 📖 Teoria

#### Requests e Limits — a base do HPA

Antes de falar em HPA, é essencial entender requests e limits, porque o HPA usa o **request** como referência para calcular a utilização:

```
REQUESTS (reserva):
→ O Scheduler usa o request para decidir em qual nó alocar o pod
→ "Garanto que este pod terá pelo menos X CPU e Y memória"
→ Sem request = 0 → pod pode ser agendado em nó sem recursos livres

LIMITS (teto):
→ O máximo que o container pode consumir
→ CPU: container é throttled (desacelerado) ao atingir o limit
→ Memory: container é MORTO (OOMKilled) ao ultrapassar o limit
```

**Exemplo prático com nginx-alpine:**
```yaml
resources:
  requests:
    cpu: "50m"    # garante 0.05 core para este pod
    memory: "32Mi"
  limits:
    cpu: "100m"   # nunca usa mais que 0.1 core
    memory: "64Mi"
```

**Como o HPA usa isso:**
```
request = 50m CPU (= 100%)

Pod usando 25m CPU → utilização = 25/50 = 50%
Pod usando 40m CPU → utilização = 40/50 = 80%

Com target = 50%, o HPA escala quando utilização > 50%
```

#### O que é HPA?

HPA ajusta automaticamente o número de réplicas de um Deployment/StatefulSet baseado em métricas observadas vs um target.

```
HPA Monitoring Loop (a cada 15s):
  1. Coleta métrica atual (ex: CPU = 80% do request)
  2. Compara com target (ex: CPU target = 50%)
  3. Calcula réplicas necessárias:
     replicas_desejadas = replicas_atuais × (métrica_atual / target)
     = 2 × (80% / 50%) = 3.2 → arredonda para 4
  4. Atualiza Deployment para 4 réplicas
```

#### Requisitos

- **metrics-server** instalado e funcionando
- **Resources requests definidos no Deployment** (HPA por CPU usa request como base 100%)
- HPA v2 (default em K8s >= 1.23) suporta múltiplas métricas

#### Comportamento de Scaling (Crítico!)

Sem configuração de behavior, o HPA pode:
- **Scale down muito rápido:** remove pods antes da carga terminar
- **Scale up muito lento:** novos pods demoram a aparecer sob pico

---

### 📄 Exemplos YAML

#### HPA para nginx-alpine

Este é o arquivo `examples/09-nginx-hpa.yaml`. Ele referencia o Deployment `nginx-alpine` criado ao longo do curso:

```yaml
# examples/09-nginx-hpa.yaml
# ⚠️  behavior configurado para demonstração — ver nota abaixo sobre valores de produção
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: nginx-alpine
  labels:
    app: nginx
    version: alpine
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: nginx-alpine         # O mesmo Deployment que usamos desde a aula 03!

  minReplicas: 2               # Nunca cai abaixo de 2
  maxReplicas: 5               # Máximo 5 réplicas (ajuste para seu cluster)

  metrics:
  - type: Resource
    resource:
      name: cpu
      target:
        type: Utilization      # % do CPU request (definido no Deployment)
        averageUtilization: 50 # Target: 50% de uso médio de CPU

  behavior:
    scaleUp:
      stabilizationWindowSeconds: 60   # DEMO: 60s | Produção: 0–60s (scale up pode ser agressivo)
      policies:
      - type: Pods
        value: 2               # DEMO: +2 pods/ciclo | Produção: ajuste ao workload
        periodSeconds: 60
    scaleDown:
      stabilizationWindowSeconds: 60   # DEMO: 60s para ver o efeito em aula
                                       # Produção: 300s+ — protege contra picos passageiros
      policies:
      - type: Pods
        value: 2               # DEMO: -2 pods/ciclo | Produção: 1 pod/ciclo (mais seguro)
        periodSeconds: 60
```

> ⚠️ **Valores de produção para `scaleDown`:** o arquivo usa `stabilizationWindowSeconds: 60` e `value: 2` para que o scale down seja visível durante a aula. Em produção, use `stabilizationWindowSeconds: 300` (ou mais) e `value: 1` — isso evita remover pods em excesso durante quedas momentâneas de carga e reduz o risco de degradação do serviço.

> **Pré-requisitos do HPA:**
> 1. Metrics-server instalado e funcionando
> 2. Deployment com `resources.requests.cpu` definido
> 3. **ConfigMap `nginx-config` existente** — o `07-nginx-deployment-configmap.yaml` monta essa ConfigMap via volume; sem ela o pod não sobe e o HPA nunca consegue coletar métricas
> 4. **Service `nginx-alpine` existente** — o teste de carga precisa de um endpoint DNS estável dentro do cluster para alcançar os pods

---

### ⚙️ Setup do Ambiente

#### 1. Metrics Server

O HPA depende do metrics-server para ler o uso de CPU dos pods. Se ainda não estiver instalado no seu cluster:

```bash
# Instalar
kubectl apply -f https://github.com/kubernetes-sigs/metrics-server/releases/latest/download/components.yaml

# Ajuste obrigatório para kind (kubelets com certificado auto-assinado)
kubectl patch deployment metrics-server -n kube-system \
  --type json \
  -p '[{"op":"add","path":"/spec/template/spec/containers/0/args/-","value":"--kubelet-insecure-tls"}]'

# Aguardar estar pronto
kubectl rollout status deployment/metrics-server -n kube-system
```

#### 2. Deployment + Service + ConfigMap

```bash
# Aplicar na ordem correta
kubectl apply -f examples/06-nginx-configmap.yaml        # ConfigMap montada pelo Deployment
kubectl apply -f examples/07-nginx-deployment-configmap.yaml
kubectl apply -f examples/04-nginx-service.yaml          # Service ClusterIP — necessário para o teste de carga

# Aguardar pods Running
kubectl rollout status deployment/nginx-alpine

# Confirmar que o metrics-server já tem dados (aguardar até 60s se necessário)
kubectl top pods -l app=nginx
```

> **`<unknown>` nos targets é normal** no primeiro minuto após aplicar o HPA — o metrics-server coleta métricas a cada 60 segundos. Se após 2 minutos ainda mostrar `<unknown>`, verifique se os pods estão Running com `kubectl get pods` e se o metrics-server está coletando com `kubectl top pods`.

#### 3. HPA

```bash
kubectl apply -f examples/09-nginx-hpa.yaml

# Verificar (TARGETS deve sair de <unknown> após ~60s)
kubectl get hpa nginx-alpine
# NAME          REFERENCE                  TARGETS   MINPODS   MAXPODS   REPLICAS
# nginx-alpine  Deployment/nginx-alpine    3%/50%    2         5         2
```

---

### 🔧 Comandos e Teste de Carga

O `busybox wget` é sequencial — gera requisições uma por vez, o que raramente ultrapassa o threshold de CPU do nginx. O **k6** cria 50 usuários virtuais simultâneos e martela o nginx continuamente, gerando carga real o suficiente para disparar o HPA.

```bash
# ──── TERMINAL 1: monitorar HPA e pods em tempo real ────
watch kubectl get hpa,pods -l app=nginx

# ──── TERMINAL 2: disparar o teste de carga com k6 ────
# O arquivo examples/k6-nginx-load.yaml cria um ConfigMap com o script
# e um Pod que executa o k6 com 50 VUs por 120 segundos
kubectl apply -f examples/k6-nginx-load.yaml

# Acompanhar o progresso do teste (métricas do k6 em tempo real)
kubectl logs -f pod/k6-load-test

# ──── APÓS O TESTE ────
# Ver o HPA tomando decisão de scale down (aguardar ~5min pelo stabilizationWindow)
kubectl describe hpa nginx-alpine

# Limpar o pod do k6
kubectl delete -f examples/k6-nginx-load.yaml
```

---

### ✅ Exercícios

**Exercício 11.1 — HPA para nginx-alpine com k6**

```bash
# 1. Setup completo (métricas + workload + HPA)
kubectl apply -f https://github.com/kubernetes-sigs/metrics-server/releases/latest/download/components.yaml
kubectl patch deployment metrics-server -n kube-system \
  --type json \
  -p '[{"op":"add","path":"/spec/template/spec/containers/0/args/-","value":"--kubelet-insecure-tls"}]'
kubectl rollout status deployment/metrics-server -n kube-system

kubectl apply -f examples/06-nginx-configmap.yaml
kubectl apply -f examples/07-nginx-deployment-configmap.yaml
kubectl apply -f examples/04-nginx-service.yaml
kubectl rollout status deployment/nginx-alpine

kubectl apply -f examples/09-nginx-hpa.yaml

# 2. Aguardar o HPA ter dados (até 60s)
kubectl get hpa nginx-alpine

# 3. Terminal 1 — monitorar
watch kubectl get hpa,pods -l app=nginx

# 4. Terminal 2 — disparar carga com k6 (50 VUs × 120s)
kubectl apply -f examples/k6-nginx-load.yaml
kubectl logs -f pod/k6-load-test

# 5. Observar o HPA escalando (procurar REPLICAS aumentando no Terminal 1)

# 6. Após o teste, observar scale down (~5 min pelo stabilizationWindow)
kubectl describe hpa nginx-alpine | grep -A5 "Events"

# 7. Limpeza
kubectl delete -f examples/k6-nginx-load.yaml
```

**🔴 Desafio 11.2 — HPA agressivo vs conservador**

Crie duas variantes do `examples/09-nginx-hpa.yaml` com comportamentos diferentes:
- `nginx-hpa-agressivo.yaml`: `scaleUp.stabilizationWindow=0`, `scaleDown.stabilizationWindow=30`
- `nginx-hpa-conservador.yaml`: `scaleUp.stabilizationWindow=120`, `scaleDown.stabilizationWindow=600`

Aplique carga com o mesmo load-test e compare o comportamento dos dois.

> **Reflexão:** quando usar cada abordagem? Um nginx servindo conteúdo estático pode ser agressivo. Um backend com estado (como o Cable Force) precisa ser conservador.

<details>
<summary>💡 Precisa de ajuda? Clique aqui para ver a solução</summary>

```yaml
# nginx-hpa-agressivo.yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: nginx-alpine-agressivo
  labels:
    app: nginx
    profile: agressivo
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: nginx-alpine
  minReplicas: 2
  maxReplicas: 10
  metrics:
  - type: Resource
    resource:
      name: cpu
      target:
        type: Utilization
        averageUtilization: 50
  behavior:
    scaleUp:
      stabilizationWindowSeconds: 0    # Scale up imediatamente
      policies:
      - type: Pods
        value: 4                       # +4 pods por ciclo (muito agressivo)
        periodSeconds: 15
      - type: Percent
        value: 100                     # Dobra o número de pods
        periodSeconds: 15
      selectPolicy: Max                # Usa a política mais agressiva
    scaleDown:
      stabilizationWindowSeconds: 30   # Scale down rápido (30s)
      policies:
      - type: Pods
        value: 2                       # -2 pods por ciclo
        periodSeconds: 15
---
# nginx-hpa-conservador.yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: nginx-alpine-conservador
  labels:
    app: nginx
    profile: conservador
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: nginx-alpine
  minReplicas: 2
  maxReplicas: 10
  metrics:
  - type: Resource
    resource:
      name: cpu
      target:
        type: Utilization
        averageUtilization: 50
  behavior:
    scaleUp:
      stabilizationWindowSeconds: 120  # Aguarda 2min antes de escalar
      policies:
      - type: Pods
        value: 1                       # +1 pod por ciclo (conservador)
        periodSeconds: 60
    scaleDown:
      stabilizationWindowSeconds: 600  # Aguarda 10min antes de reduzir
      policies:
      - type: Pods
        value: 1                       # -1 pod por ciclo (muito conservador)
        periodSeconds: 120
```

```bash
# ════ SETUP ══════════════════════════════════════════════════════════════
# Garantir que o ambiente está pronto
kubectl apply -f examples/06-nginx-configmap.yaml
kubectl apply -f examples/07-nginx-deployment-configmap.yaml
kubectl apply -f examples/04-nginx-service.yaml
kubectl rollout status deployment/nginx-alpine

# ════ TESTE 1: HPA AGRESSIVO ═════════════════════════════════════════════
kubectl apply -f nginx-hpa-agressivo.yaml

# Terminal 1: monitorar
watch kubectl get hpa,pods -l app=nginx

# Terminal 2: disparar carga
kubectl apply -f examples/k6-nginx-load.yaml
kubectl logs -f pod/k6-load-test

# Observações esperadas:
# - Scale up RÁPIDO: de 2 para 6+ pods em ~1 minuto
# - Scale down RÁPIDO: volta para 2 pods em ~2 minutos após o teste

# Limpar
kubectl delete -f examples/k6-nginx-load.yaml
kubectl delete hpa nginx-alpine-agressivo
sleep 120  # aguardar scale down

# ════ TESTE 2: HPA CONSERVADOR ══════════════════════════════════════════
kubectl apply -f nginx-hpa-conservador.yaml

# Terminal 1: monitorar
watch kubectl get hpa,pods -l app=nginx

# Terminal 2: disparar carga
kubectl apply -f examples/k6-nginx-load.yaml
kubectl logs -f pod/k6-load-test

# Observações esperadas:
# - Scale up LENTO: de 2 para 3, depois 4... gradualmente
# - Scale down MUITO LENTO: pode levar 15+ minutos para voltar a 2

# Ver histórico de decisões do HPA
kubectl describe hpa nginx-alpine-conservador | grep -A 20 "Events"

# Limpar
kubectl delete -f examples/k6-nginx-load.yaml
kubectl delete hpa nginx-alpine-conservador
```

**Comparação:**

| Aspecto | Agressivo | Conservador |
|---------|-----------|-------------|
| **Scale up** | Imediato, +4 pods/ciclo | 2min de espera, +1 pod/ciclo |
| **Scale down** | 30s de espera, -2 pods/ciclo | 10min de espera, -1 pod/ciclo |
| **Uso ideal** | Apps stateless, tráfego previsível | Apps com estado, conexões longas |
| **Risco** | Pode escalar demais em picos curtos | Pode não escalar rápido o suficiente |
| **Custo** | Maior (mais pods ociosos) | Menor (escala conservadoramente) |

**Quando usar cada um:**

**Agressivo:**
- Nginx servindo conteúdo estático
- APIs stateless com latência crítica
- E-commerce em Black Friday (prefere over-provisioning)

**Conservador:**
- Backend com WebSocket (Cable Force)
- Apps com warm-up lento (JVM, ML models)
- Bancos de dados (StatefulSet)
- Quando custo é mais importante que latência
</details>

---

# 🟦 MÓDULO 5 — TROUBLESHOOTING

---

## AULA 12 — Debugging de Pods, Workloads e Rede

### 🎯 Objetivos da Aula
- Identificar e resolver os erros mais comuns de Pod (CrashLoop, OOMKilled, ImagePullBackOff)
- Diagnosticar problemas de Service (endpoints vazios, targetPort errado)
- Debugar HTTPRoute da Gateway API (parentRef, PROGRAMMED status)
- Reconhecer o impacto de NetworkPolicy no tráfego
- Desenvolver um mental model de troubleshooting em camadas: Pod → Service → Gateway → Rede

---

### 📖 Teoria — Mental Model de Troubleshooting

```
Quando algo não funciona, siga esta ordem:

1. OBSERVE: kubectl get pods, get events
   → Qual é o status/erro?

2. DESCREVA: kubectl describe pod <nome>
   → Events revelam o que aconteceu

3. LOGS: kubectl logs <pod> --previous
   → O que o container diz sobre o problema?

4. ACESSE: kubectl exec ou ephemeral container
   → Testar conectividade, arquivos, env vars

5. COMPARE: kubectl diff
   → O que mudou recentemente?
```

---

### 📋 Guia dos Erros Mais Comuns

#### 🔴 CrashLoopBackOff

```
Significado: Container inicia, crasha, K8s reinicia, repeat.
             O intervalo entre restarts aumenta exponencialmente.
```

```bash
# Diagnóstico
kubectl describe pod <pod>            # Veja "Last State" e "Exit Code"
kubectl logs <pod> --previous         # Logs do crash anterior (CRÍTICO!)
kubectl logs <pod>                    # Logs do atual (se já crashou de novo)

# Causas comuns e soluções:
# Exit Code 1: erro da aplicação → veja os logs
# Exit Code 137: OOMKilled → aumente memory limit
# Exit Code 139: Segfault → bug no código
# Exit Code 1 + "exec format error": imagem para arquitetura errada (arm vs amd64)
```

#### 🔴 ImagePullBackOff / ErrImagePull

```
Significado: K8s não consegue fazer pull da imagem.
```

```bash
kubectl describe pod <pod>   # Evento mostra o erro exato

# Causas e soluções:
# 1. Imagem não existe / typo no nome
kubectl run teste --image=nginx:1.99.0  # Vai dar ImagePullBackOff

# 2. Registry privado sem secret
kubectl create secret docker-registry regcred \
  --docker-server=meu-registry.com \
  --docker-username=user \
  --docker-password=pass

# 3. Rede bloqueada
kubectl exec <qualquer-pod> -- curl https://registry-1.docker.io  # testa conectividade
```

#### 🔴 Pending

```
Significado: Pod aguardando ser agendado em um nó.
```

```bash
kubectl describe pod <pod>   # Seção "Events" mostra por que não agendou

# Causas comuns:
# 1. Recursos insuficientes nos nós
kubectl describe nodes | grep -A 5 "Allocated resources"

# 2. NodeSelector/Affinity incompatível
kubectl get nodes --show-labels | grep <label-necessário>

# 3. Taints sem toleration correspondente
kubectl describe nodes | grep Taints

# 4. PVC não foi criado / está Pending
kubectl get pvc
kubectl describe pvc <nome>
```

#### 🔴 OOMKilled

```
Significado: Container ultrapassou o memory limit e foi morto.
Exit Code: 137
```

```bash
kubectl describe pod <pod> | grep -A 10 "Last State"
# Last State:     Terminated
#   Reason:       OOMKilled
#   Exit Code:    137

# Solução: aumentar o memory limit
# Investigação: qual é o pico de memória real?
kubectl top pods --sort-by=memory

# Ou ver no Prometheus/Grafana:
# container_memory_working_set_bytes{container="meu-container"}
```

#### 🔴 CreateContainerConfigError

```
Significado: Erro ao montar configuração (Secret/ConfigMap não existe).
```

```bash
kubectl describe pod <pod>   # Mostra qual Secret/ConfigMap está faltando

# Verificar o que existe
kubectl get secrets
kubectl get configmaps

# Recrear o Secret faltante
kubectl create secret generic nome-do-secret --from-literal=chave=valor
```

---

### 🔧 Ferramentas de Debugging

```bash
# ──── EPHEMERAL CONTAINERS (K8s >= 1.23) ────
# Adiciona um container temporário de debug a um pod em execução
# Útil quando a imagem não tem bash/curl/etc.
kubectl debug -it <pod> --image=busybox:1.36 --target=<container>

# ──── COPIAR POD PARA DEBUGAR ────
# Cria uma cópia do pod com shell (sem liveness probe para não reiniciar)
kubectl debug <pod> -it --copy-to=debug-pod --container=<container>

# ──── SHELL NO NÓ (PERIGOSO — apenas prod emergência) ────
kubectl debug node/<node-name> -it --image=ubuntu

# ──── EVENTS DO NAMESPACE ────
kubectl get events --sort-by=.lastTimestamp
kubectl get events --field-selector type=Warning          # Só warnings
kubectl get events --field-selector involvedObject.name=<pod>  # Pod específico

# ──── INSPECIONAR RECURSOS NO FORMATO ÚTIL ────
kubectl get pod <pod> -o jsonpath='{.status.containerStatuses[0].state}'
kubectl get pod <pod> -o jsonpath='{.status.conditions}'

# ──── NETSHOOT — POD DE DEBUG DE REDE ────
kubectl run netshoot \
  --image=nicolaka/netshoot:v0.13 \
  --rm -it --restart=Never \
  -- bash
# Dentro: tcpdump, nslookup, curl, netstat, traceroute, etc.
```

---

### ✅ Exercícios de Troubleshooting com nginx-alpine

**Exercício 12.1 — CrashLoopBackOff no nginx**

```bash
# Crie um nginx com comando inválido (substitui o entrypoint)
kubectl apply -f - <<EOF
apiVersion: v1
kind: Pod
metadata:
  name: nginx-crash
  labels:
    app: nginx
spec:
  containers:
  - name: nginx
    image: nginx:1.28-alpine
    command: ["/bin/false"]   # sai imediatamente com código 1
EOF

# Observe a progressão em tempo real (aguarde ~30s até aparecer CrashLoopBackOff):
kubectl get pod nginx-crash -w
# Ctrl+C quando ver CrashLoopBackOff, depois:

# Diagnostique:
kubectl get pod nginx-crash          # STATUS: CrashLoopBackOff
kubectl describe pod nginx-crash     # Veja "Last State", "Exit Code" e "Restart Count"
kubectl logs nginx-crash --previous  # Logs do crash anterior (CRÍTICO!)

# Corrija: remova o command para o nginx iniciar normalmente
kubectl delete pod nginx-crash
kubectl run nginx-ok --image=nginx:1.28-alpine   # sem command customizado
```

**Exercício 12.2 — ImagePullBackOff no nginx**

```bash
# Deploy com imagem inexistente
kubectl create deployment nginx-typo --image=nginx:1.28-alpino  # typo!
kubectl get pods -w    # Observe: ErrImagePull → ImagePullBackOff

# Diagnostique o erro exato:
kubectl describe pod <nome-do-pod> | grep -A 5 "Events"
# Vai mostrar: Failed to pull image "nginx:1.28-alpino": ... manifest unknown

# Corrija:
kubectl set image deployment/nginx-typo nginx=nginx:1.28-alpine
kubectl rollout status deployment/nginx-typo
```

**Exercício 12.3 — CreateContainerConfigError no nginx**

```bash
# Crie um nginx que referencia variável de ambiente de ConfigMap inexistente
# IMPORTANTE: configMapKeyRef (env var) → CreateContainerConfigError
#             volume configMap inexistente → ContainerCreating (erro diferente!)
kubectl apply -f - <<EOF
apiVersion: v1
kind: Pod
metadata:
  name: nginx-sem-config
  labels:
    app: nginx
spec:
  containers:
  - name: nginx
    image: nginx:1.28-alpine
    env:
    - name: NGINX_CONFIG_VALUE
      valueFrom:
        configMapKeyRef:
          name: nginx-config-que-nao-existe   # ConfigMap não existe!
          key: NGINX_CONFIG_VALUE             # key dentro do ConfigMap
          optional: false   # false = falha se não encontrar
EOF

# Observe o status:
kubectl get pod nginx-sem-config    # STATUS: CreateContainerConfigError
kubectl describe pod nginx-sem-config | grep -A 5 "Events"

# Corrija criando o ConfigMap esperado (key deve bater com o configMapKeyRef acima):
kubectl create configmap nginx-config-que-nao-existe --from-literal=NGINX_CONFIG_VALUE=ok
# O pod vai subir automaticamente após o ConfigMap existir
kubectl get pod nginx-sem-config -w   # acompanhe a recuperação

# Limpeza:
kubectl delete pod nginx-sem-config
kubectl delete configmap nginx-config-que-nao-existe
```

**Exercício 12.4 — OOMKilled no nginx**

```bash
# nginx com memory limit muito baixo
kubectl apply -f - <<EOF
apiVersion: v1
kind: Pod
metadata:
  name: nginx-oom
  labels:
    app: nginx
spec:
  containers:
  - name: nginx
    image: nginx:1.28-alpine
    resources:
      requests:
        memory: "4Mi"
      limits:
        memory: "4Mi"   # 4Mi é insuficiente para o nginx arrancar!
EOF

# Observe o OOMKilled:
kubectl get pod nginx-oom -w
kubectl describe pod nginx-oom | grep -A 5 "Last State"
# Last State: Terminated, Reason: OOMKilled, Exit Code: 137

# Corrija ajustando os limits para valores realistas:
# nginx:1.28-alpine usa ~10-15Mi em idle
kubectl delete pod nginx-oom
```

**🔴 Desafio 12.5 — Murder Mystery do nginx-alpine**

Aplique o YAML abaixo e resolva **todos** os 6 bugs em sequência, sem pular etapas. Cada camada de problema só se revela depois que a anterior é corrigida.

```bash
export GATEWAY_IP=$(kubectl get gateway nginx-gateway \
  -o jsonpath='{.status.addresses[0].value}')

kubectl apply -f - <<EOF
---
# RECURSO 1: Deployment — 2 bugs de runtime
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx-misterio
spec:
  replicas: 2
  selector:
    matchLabels:
      app: nginx-misterio
  template:
    metadata:
      labels:
        app: nginx-misterio
    spec:
      containers:
      - name: nginx
        image: nginx:1.28-alpino       # BUG 1: typo → ImagePullBackOff
        env:
        - name: APP_ENV
          valueFrom:
            configMapKeyRef:
              name: nginx-mystery-cfg  # BUG 2: ConfigMap não existe → CreateContainerConfigError
              key: env
---
# RECURSO 2: Service — 2 bugs de rede
apiVersion: v1
kind: Service
metadata:
  name: nginx-misterio
spec:
  selector:
    app: nginx-misteryio   # BUG 3: typo (misteryio ≠ misterio) → endpoints vazios
  ports:
  - port: 80
    targetPort: 8080       # BUG 4: nginx escuta na 80, não na 8080 → connection refused
---
# RECURSO 3: HTTPRoute — 1 bug de Gateway API
apiVersion: gateway.networking.k8s.io/v1
kind: HTTPRoute
metadata:
  name: nginx-misterio-route
spec:
  parentRefs:
  - name: gateway-errado   # BUG 5: gateway não existe → HTTPRoute fica NotReady
    namespace: default
  hostnames:
  - "misterio.$GATEWAY_IP.nip.io"
  rules:
  - backendRefs:
    - name: nginx-misterio
      port: 80
---
# RECURSO 4: NetworkPolicy — 1 bug de isolamento de rede
# ⚠️ NetworkPolicy só é aplicada por CNIs que suportam (Calico, Cilium).
# Em kind com kindnet, a policy é aceita mas NÃO é aplicada.
# Inclusa aqui para reconhecimento do padrão em produção.
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: nginx-misterio-netpol
spec:
  podSelector:
    matchLabels:
      app: nginx-misterio
  policyTypes:
  - Ingress
  ingress:
  - from:
    - podSelector:
        matchLabels:
          role: frontend-only  # BUG 6: Gateway não tem essa label → bloqueia tráfego
EOF
```

**Roteiro de investigação (4 fases — resolva nessa ordem):**

```bash
# ════ FASE 1: Fazer o pod subir ════════════════════════════════════════════
kubectl get pods -l app=nginx-misterio         # Qual o status?
kubectl describe pod <nome>                    # O que diz o Events?
kubectl logs <nome>                            # Há mensagem de erro?

# BUG 1 → imagem com typo. Corrija o Deployment:
#   image: nginx:1.28-alpine  (não alpino)

# BUG 2 → ConfigMap ausente. Crie-o ou remova a referência:
kubectl create configmap nginx-mystery-cfg --from-literal=env=producao
# Aguardar o pod ficar Running antes de avançar
kubectl rollout status deployment/nginx-misterio


# ════ FASE 2: Fazer o Service rotear para os pods ════════════════════════
kubectl get endpoints nginx-misterio           # Endpoints vazios?
kubectl describe service nginx-misterio        # Qual o Selector?
kubectl get pods -l app=nginx-misterio --show-labels  # Labels reais dos pods

# BUG 3 → selector com typo. Corrija sem deletar o Service:
kubectl patch svc nginx-misterio \
  -p '{"spec":{"selector":{"app":"nginx-misterio"}}}'
kubectl get endpoints nginx-misterio           # Agora deve mostrar IPs

# BUG 4 → targetPort errado. Nginx escuta na 80, Service aponta para 8080:
POD_IP=$(kubectl get endpoints nginx-misterio \
  -o jsonpath='{.subsets[0].addresses[0].ip}')
kubectl run teste --image=curlimages/curl:8.6.0 --rm -it --restart=Never \
  -- curl http://$POD_IP:80     # funciona
kubectl run teste --image=curlimages/curl:8.6.0 --rm -it --restart=Never \
  -- curl http://nginx-misterio  # recusa conexão → porta errada no Service!
kubectl patch svc nginx-misterio \
  -p '{"spec":{"ports":[{"port":80,"targetPort":80}]}}'


# ════ FASE 3: Fazer a Gateway API rotear ════════════════════════════════
kubectl get httproute nginx-misterio-route     # PROGRAMMED = False?
kubectl describe httproute nginx-misterio-route  # ResolvedRefs: qual o erro?

# BUG 5 → parentRef aponta para gateway inexistente:
kubectl get gateway                            # Nome real do gateway
kubectl patch httproute nginx-misterio-route --type merge \
  -p '{"spec":{"parentRefs":[{"name":"nginx-gateway","namespace":"default"}]}}'
kubectl get httproute nginx-misterio-route     # PROGRAMMED deve virar True

# Testar acesso via Gateway
curl http://misterio.$GATEWAY_IP.nip.io


# ════ FASE 4: NetworkPolicy (produção) ══════════════════════════════════
# BUG 6 → NetworkPolicy restringe ingress apenas para pods com role=frontend-only.
# O Gateway não tem essa label → todo tráfego externo é bloqueado.
# Sintoma em produção: curl retorna "connection timed out" mesmo com HTTPRoute OK.
#
# Diagnóstico com netshoot (a partir de dentro do cluster):
kubectl run netshoot --image=nicolaka/netshoot:v0.13 --rm -it --restart=Never \
  -- curl http://nginx-misterio   # funciona (pod → pod, mesma regra podSelector)
# De fora (via Gateway): timeout → NetworkPolicy bloqueando
#
# Correção: deletar a NetworkPolicy ou ampliar o ingress
kubectl delete networkpolicy nginx-misterio-netpol
# OU corrigir para permitir todo ingress na porta 80:
# kubectl patch networkpolicy nginx-misterio-netpol --type merge \
#   -p '{"spec":{"ingress":[{"ports":[{"port":80}]}]}}'
```

> **Placar:** 6 bugs encontrados? Debugging completo do stack: Pod → Service → Gateway API → rede.

---

## AULA 13 — Produtividade com kubectl

### 🎯 Objetivos da Aula
- Gerenciar múltiplos clusters com kubeconfig, kubectx e kubens
- Acompanhar logs de múltiplos pods simultaneamente com stern
- Executar comandos em múltiplos contextos com kubectl-foreach
- Instalar e gerenciar plugins com krew
- Usar kubectl neat, kubectl tree e k9s no dia a dia
- Criar aliases e padrões de shell que eliminam atrito

---

### 📖 Teoria

#### O arquivo kubeconfig

O kubectl usa `~/.kube/config` para saber como conectar ao cluster. O arquivo tem três seções:

```
clusters  → endereços e certificados dos clusters
users     → credenciais de autenticação (token, cert, exec)
contexts  → par nomeado (cluster + user + namespace)
           └─ o contexto ativo define onde kubectl opera
```

Na prática, um engenheiro alterna entre dev, staging, prod e clusters de clientes múltiplas vezes por dia. Fazer isso com `kubectl config use-context` manualmente é lento e sujeito a erros — é onde entram as ferramentas desta aula.

#### A camada de plugins: krew

O **krew** é o gerenciador oficial de plugins do kubectl. Quase todas as ferramentas desta aula são instaláveis por ele, o que centraliza instalação e atualização.

```
krew install ctx      → kubectx (troca contextos)
krew install ns       → kubens  (troca namespaces)
krew install stern    → stern   (logs multipod)
krew install foreach  → kubectl-foreach (multi-cluster)
krew install neat     → kubectl-neat (YAML limpo)
krew install tree     → kubectl-tree (hierarquia de recursos)
```

---

### 🔧 kubectl config — built-in

```bash
# ──── INSPECIONAR ────
kubectl config view                            # kubeconfig completo
kubectl config view --minify                   # só o contexto ativo
kubectl config current-context                 # nome do contexto ativo

# ──── LISTAR E TROCAR CONTEXTOS ────
kubectl config get-contexts                    # todos os contextos
kubectl config use-context kind-gateway-cluster

# ──── NAMESPACE PADRÃO DO CONTEXTO ────
# Evita ter que passar -n em todo comando
kubectl config set-context --current --namespace=nginx-resources
kubectl get pods          # já opera em nginx-resources sem -n
kubectl config set-context --current --namespace=default  # resetar

# ──── MÚLTIPLOS ARQUIVOS KUBECONFIG ────
# Merge temporário: útil para acessar clusters de clientes
export KUBECONFIG=~/.kube/config:~/.kube/config-staging:~/.kube/config-prod
kubectl config get-contexts   # contextos dos 3 arquivos juntos

# Merge permanente (gera arquivo único)
kubectl config view --flatten > ~/.kube/config-merged
```

---

### 🔧 krew — gerenciador de plugins

#### Instalação

```bash
(
  set -x; cd "$(mktemp -d)" &&
  OS="$(uname | tr '[:upper:]' '[:lower:]')" &&
  ARCH="$(uname -m | sed -e 's/x86_64/amd64/' -e 's/arm.*$/arm/')" &&
  KREW="krew-${OS}_${ARCH}" &&
  curl -fsSLO "https://github.com/kubernetes-sigs/krew/releases/latest/download/${KREW}.tar.gz" &&
  tar zxvf "${KREW}.tar.gz" &&
  ./"${KREW}" install krew
)

# Adicionar ao PATH
echo 'export PATH="${KREW_ROOT:-$HOME/.krew}/bin:$PATH"' >> ~/.zshrc
source ~/.zshrc
```

#### Uso básico

```bash
kubectl krew search                  # buscar plugins disponíveis
kubectl krew install <plugin>        # instalar
kubectl krew upgrade                 # atualizar todos os plugins
kubectl krew list                    # listar instalados
kubectl krew uninstall <plugin>      # remover

# Instalar os essenciais de uma vez
kubectl krew install ctx ns neat tree stern foreach
```

---

### 🔧 kubectx + kubens

```bash
# ──── kubectx: contextos ────
kubectx                              # lista contextos (atual em destaque)
kubectx kind-gateway-cluster         # trocar para esse contexto
kubectx -                            # voltar para o contexto ANTERIOR (como cd -)
kubectx prod=kind-gateway-cluster    # renomear contexto
kubectx -d contexto-antigo           # deletar contexto do kubeconfig

# ──── kubens: namespaces ────
kubens                               # lista namespaces
kubens nginx-resources               # trocar para esse namespace
kubens -                             # voltar para o namespace anterior

# Com fzf instalado, kubectx e kubens abrem um seletor interativo
```

---

### 🔧 stern — logs de múltiplos pods

O `kubectl logs` opera em um pod por vez. O **stern** acompanha todos os pods que batem num padrão simultaneamente, com cores por pod e filtros de regex.

```bash
# ──── POR NOME DE POD ────
stern nginx-alpine                   # todos os pods com "nginx-alpine" no nome
stern nginx                          # qualquer pod com "nginx"

# ──── POR LABEL ────
stern -l app=nginx                   # label selector

# ──── ESCOPO ────
stern nginx -n kube-system           # namespace específico
stern nginx -A                       # todos os namespaces

# ──── FILTROS ────
stern nginx --include "error|warn"   # só linhas com "error" ou "warn"
stern nginx --exclude "health"       # excluir linhas de health check
stern nginx --tail 20                # últimas 20 linhas de cada pod
stern nginx --since 5m               # só logs dos últimos 5 minutos

# ──── FORMATO ────
stern nginx --template '{{.PodName}} | {{.Message}}'
stern nginx --no-follow              # imprimir e sair (não seguir)
```

---

### 🔧 kubectl-foreach — multi-cluster

Executa qualquer comando kubectl em múltiplos contextos de uma vez. Essencial para times que gerenciam muitos clusters.

```bash
# Ver pods em TODOS os contextos do kubeconfig
kubectl foreach -- get pods -A

# Filtrar contextos por nome
kubectl foreach --contexts staging,prod -- get pods -n meu-app

# Verificar versão do Kubernetes em todos os clusters
kubectl foreach -- version --short

# Aplicar um manifest em múltiplos clusters
kubectl foreach --contexts cluster-a,cluster-b \
  -- apply -f examples/07-nginx-deployment-configmap.yaml

# Checar status de todos os deployments em staging e prod
kubectl foreach --contexts staging,prod \
  -- rollout status deployment/nginx-alpine -n meu-app
```

---

### 🔧 kubectl neat e kubectl tree

#### kubectl neat — YAML sem ruído

Remove campos gerados automaticamente (`managedFields`, `creationTimestamp`, `resourceVersion`, etc.) que poluem o output do kubectl:

```bash
# Sem neat: YAML com centenas de linhas geradas
kubectl get deployment nginx-alpine -o yaml

# Com neat: só o que você escreveu
kubectl get deployment nginx-alpine -o yaml | kubectl neat

# Exportar Deployment limpo para versionamento no Git
kubectl get deployment nginx-alpine -o yaml | kubectl neat > deploy-clean.yaml

# Comparar os dois
kubectl get pod $(kubectl get pod -l app=nginx -o name | head -1) \
  -o yaml | kubectl neat
```

#### kubectl tree — hierarquia de recursos

Mostra a árvore de ownership (quem controla quem):

```bash
kubectl tree deployment nginx-alpine
# NAMESPACE  NAME                                  READY  AGE
# default    Deployment/nginx-alpine               -      15m
# default    └─ReplicaSet/nginx-alpine-6dcf465dbd  -      15m
# default      ├─Pod/nginx-alpine-6dcf465dbd-abc1  True   15m
# default      └─Pod/nginx-alpine-6dcf465dbd-def2  True   15m

# Também funciona com outros recursos
kubectl tree gateway nginx-gateway
kubectl tree hpa nginx-alpine
```

---

### 🔧 k9s — terminal UI

Interface visual no terminal para navegar, inspecionar e operar recursos sem digitar comandos:

```bash
# Instalação
brew install k9s
# ou
curl -sS https://webinstall.dev/k9s | bash

k9s                              # contexto atual
k9s --context kind-gateway-cluster
k9s --namespace nginx-resources
```

Atalhos essenciais dentro do k9s:

```
:pod        → navegar pods          :deploy     → deployments
:svc        → services              :hpa        → HPAs
:ns         → namespaces            :ctx        → contextos

d           → describe              l           → logs
e           → editar YAML           s           → shell no container
ctrl+d      → deletar               /           → filtrar por nome
esc         → voltar                ?           → ajuda
```

---

### 🔧 Aliases e padrões de shell

Adicione ao `~/.zshrc` ou `~/.bashrc`:

```bash
# Alias principal
alias k=kubectl

# Get rápido
alias kgp='kubectl get pods'
alias kgpA='kubectl get pods -A'
alias kgd='kubectl get deployments'
alias kgs='kubectl get services'
alias kge='kubectl get events --sort-by=.lastTimestamp'
alias kgn='kubectl get nodes'

# Describe e logs
alias kdp='kubectl describe pod'
alias kdd='kubectl describe deployment'
alias kl='kubectl logs'
alias klf='kubectl logs -f'

# Apply / delete
alias kaf='kubectl apply -f'
alias kdf='kubectl delete -f'

# Namespace do contexto atual
alias kn='kubectl config set-context --current --namespace'
```

#### Padrões úteis

```bash
# Gerar YAML sem criar no cluster (dry-run)
kubectl create deployment meu-app --image=nginx:1.28-alpine \
  --dry-run=client -o yaml > meu-deployment.yaml

# Ver o que vai mudar antes de aplicar
kubectl diff -f examples/07-nginx-deployment-configmap.yaml

# Documentação inline da API (sem sair do terminal)
kubectl explain deployment.spec.strategy
kubectl explain pod.spec.containers.resources
kubectl explain httproute.spec.rules

# Aguardar condição — útil em scripts e CI/CD
kubectl wait --for=condition=Available deployment/nginx-alpine --timeout=60s
kubectl wait --for=condition=Ready pod -l app=nginx --timeout=60s

# Pegar o nome do primeiro pod de um deployment
kubectl get pod -l app=nginx -o jsonpath='{.items[0].metadata.name}'

# Executar comando em todos os pods de um deployment de uma vez
kubectl exec deploy/nginx-alpine -- nginx -v

# Ver todos os recursos de um namespace
kubectl get all -n nginx-resources

# Listar todos os tipos de recursos disponíveis no cluster
kubectl api-resources
```

---

### ✅ Exercícios

**Exercício 13.1 — kubectl config e kubens**

```bash
# 1. Inspecionar o kubeconfig atual
kubectl config view --minify

# 2. Ver todos os contextos
kubectl config get-contexts

# 3. Definir nginx-resources como namespace padrão do contexto
kubectl config set-context --current --namespace=nginx-resources
kubectl get pods   # sem -n, já opera em nginx-resources

# 4. Voltar para default
kubens default     # com kubens instalado
# ou:
kubectl config set-context --current --namespace=default

# 5. Criar um alias de contexto
kubectl config rename-context kind-gateway-cluster gateway
kubectl config get-contexts
kubectl config rename-context gateway kind-gateway-cluster  # desfazer
```

**Exercício 13.2 — stern no nginx-alpine**

```bash
# Garantir que nginx-alpine está rodando com múltiplos pods
kubectl apply -f examples/06-nginx-configmap.yaml
kubectl apply -f examples/07-nginx-deployment-configmap.yaml
kubectl scale deployment nginx-alpine --replicas=3
kubectl rollout status deployment/nginx-alpine

# Terminal 1: stern acompanha todos os pods
stern nginx-alpine

# Terminal 2: gerar requisições para ver logs em tempo real
kubectl run load --image=busybox:1.36 --rm -it --restart=Never \
  -- sh -c 'for i in $(seq 1 20); do wget -q -O- http://nginx-alpine/; done'

# Observe como cada linha no stern é prefixada com o nome do pod
# Filtrar só linhas de acesso:
stern nginx-alpine --include "GET"

# Voltar para 1 réplica
kubectl scale deployment nginx-alpine --replicas=1
```

**🔴 Desafio 13.3 — Setup de produtividade completo**

1. Instale krew seguindo os passos da aula
2. Via krew instale: `ctx`, `ns`, `neat`, `tree`, `stern`, `foreach`
3. Adicione os aliases de shell ao `~/.zshrc` e recarregue: `source ~/.zshrc`
4. Use `kubectl tree deployment nginx-alpine` — observe a hierarquia Deployment → ReplicaSet → Pods
5. Use `kubectl get deployment nginx-alpine -o yaml | kubectl neat` e compare a quantidade de linhas com e sem neat
6. Configure k9s e navegue até os pods do nginx-alpine usando `:pod` e inspecione os logs com `l`

<details>
<summary>💡 Precisa de ajuda? Clique aqui para ver a solução</summary>

```bash
# ════ PASSO 1: Instalar krew ═════════════════════════════════════════════
(
  set -x; cd "$(mktemp -d)" &&
  OS="$(uname | tr '[:upper:]' '[:lower:]')" &&
  ARCH="$(uname -m | sed -e 's/x86_64/amd64/' -e 's/\(arm\)\(64\)\?.*/\1\2/' -e 's/aarch64$/arm64/')" &&
  KREW="krew-${OS}_${ARCH}" &&
  curl -fsSLO "https://github.com/kubernetes-sigs/krew/releases/latest/download/${KREW}.tar.gz" &&
  tar zxvf "${KREW}.tar.gz" &&
  ./"${KREW}" install krew
)

# Adicionar ao PATH
echo 'export PATH="${KREW_ROOT:-$HOME/.krew}/bin:$PATH"' >> ~/.zshrc
source ~/.zshrc

# Verificar instalação
kubectl krew version

# ════ PASSO 2: Instalar plugins essenciais ══════════════════════════════
kubectl krew install ctx
kubectl krew install ns
kubectl krew install neat
kubectl krew install tree
kubectl krew install stern
kubectl krew install foreach

# Verificar plugins instalados
kubectl krew list

# ════ PASSO 3: Configurar aliases ════════════════════════════════════════
cat >> ~/.zshrc <<'EOF'

# ──── Kubernetes Aliases ────
alias k=kubectl
alias kgp='kubectl get pods'
alias kgpA='kubectl get pods -A'
alias kgd='kubectl get deployments'
alias kgs='kubectl get services'
alias kge='kubectl get events --sort-by=.lastTimestamp'
alias kgn='kubectl get nodes'
alias kdp='kubectl describe pod'
alias kdd='kubectl describe deployment'
alias kl='kubectl logs'
alias klf='kubectl logs -f'
alias kaf='kubectl apply -f'
alias kdf='kubectl delete -f'
alias kn='kubectl config set-context --current --namespace'

# Auto-complete
source <(kubectl completion zsh)
EOF

source ~/.zshrc

# Testar aliases
k version --client
kgp

# ════ PASSO 4: Testar kubectl tree ══════════════════════════════════════
# Garantir que nginx-alpine existe
kubectl apply -f examples/07-nginx-deployment-configmap.yaml
kubectl rollout status deployment/nginx-alpine

# Ver a hierarquia
kubectl tree deployment nginx-alpine
# NAMESPACE  NAME                                  READY  AGE
# default    Deployment/nginx-alpine               -      5m
# default    └─ReplicaSet/nginx-alpine-6dcf465dbd  -      5m
# default      ├─Pod/nginx-alpine-6dcf465dbd-abc1  True   5m
# default      └─Pod/nginx-alpine-6dcf465dbd-def2  True   5m

# Comparar com outros recursos
kubectl tree service nginx-alpine
kubectl tree hpa nginx-alpine  # se HPA estiver configurado

# ════ PASSO 5: Testar kubectl neat ══════════════════════════════════════
# Sem neat: YAML poluído com campos gerados
kubectl get deployment nginx-alpine -o yaml | wc -l
# ~150 linhas

# Com neat: apenas o essencial
kubectl get deployment nginx-alpine -o yaml | kubectl neat | wc -l
# ~50 linhas

# Comparação lado a lado
echo "=== SEM NEAT ===" > /tmp/sem-neat.yaml
kubectl get deployment nginx-alpine -o yaml >> /tmp/sem-neat.yaml
echo "=== COM NEAT ===" > /tmp/com-neat.yaml
kubectl get deployment nginx-alpine -o yaml | kubectl neat >> /tmp/com-neat.yaml

# Ver a diferença
diff /tmp/sem-neat.yaml /tmp/com-neat.yaml | head -30

# Exportar para versionamento no Git
kubectl get deployment nginx-alpine -o yaml | kubectl neat > nginx-alpine-clean.yaml

# ════ PASSO 6: Instalar e usar k9s ══════════════════════════════════════
# Instalação
brew install k9s
# ou
curl -sS https://webinstall.dev/k9s | bash

# Iniciar k9s
k9s

# Dentro do k9s:
# 1. Digite :pod e pressione Enter → lista pods
# 2. Use setas para navegar até um pod nginx-alpine
# 3. Pressione 'l' → abre logs do pod
# 4. Pressione 'd' → describe do pod
# 5. Pressione 's' → shell no container
# 6. Pressione 'e' → editar YAML do pod
# 7. Pressione '?' → ajuda com todos os atalhos
# 8. Pressione ':deploy' → lista deployments
# 9. Pressione ':svc' → lista services
# 10. Pressione ':ctx' → trocar contexto
# 11. Pressione 'Esc' → voltar
# 12. Pressione 'Ctrl+C' → sair

# ════ PASSO 7: Testar stern ═════════════════════════════════════════════
# Escalar para múltiplos pods
kubectl scale deployment nginx-alpine --replicas=3
kubectl rollout status deployment/nginx-alpine

# Terminal 1: stern acompanha todos os pods
stern nginx-alpine

# Terminal 2: gerar tráfego
kubectl run load --image=busybox:1.36 --rm -it --restart=Never \
  -- sh -c 'for i in $(seq 1 20); do wget -q -O- http://nginx-alpine/; sleep 1; done'

# Observe no Terminal 1: logs de todos os 3 pods simultaneamente, com cores

# Filtrar logs
stern nginx-alpine --include "GET"
stern nginx-alpine --exclude "health"
stern nginx-alpine --tail 10

# ════ PASSO 8: Testar kubectl-foreach ═══════════════════════════════════
# Ver todos os contextos
kubectl config get-contexts

# Executar comando em todos os contextos
kubectl foreach -- get nodes

# Filtrar contextos específicos (se tiver múltiplos)
kubectl foreach --contexts kind-gateway-cluster -- get pods -A

# ════ VERIFICAÇÃO FINAL ══════════════════════════════════════════════════
echo "✅ krew instalado: $(kubectl krew version)"
echo "✅ Plugins instalados: $(kubectl krew list | wc -l)"
echo "✅ Aliases configurados: $(alias | grep kubectl | wc -l)"
echo "✅ k9s instalado: $(k9s version 2>/dev/null | head -1)"
echo ""
echo "🎉 Setup de produtividade completo!"
```

**Atalhos essenciais do k9s:**

```
Navegação:
  :pod        → pods          :deploy     → deployments
  :svc        → services      :hpa        → HPAs
  :ns         → namespaces    :ctx        → contextos
  :node       → nodes         :pv         → persistent volumes

Ações:
  d           → describe      l           → logs
  e           → editar YAML   s           → shell
  ctrl+d      → deletar       y           → copiar YAML
  /           → filtrar       esc         → voltar
  ?           → ajuda         ctrl+c      → sair

Logs:
  l           → logs          0-9         → trocar container
  f           → follow        w           → wrap lines
  s           → toggle timestamps
```
</details>

---

# 🟦 MÓDULO 6 — PROJETO FINAL

---

## AULA 14 — Desafio

> **Repositório:** https://github.com/rmnobarra/cable-force
>
> **Imagem do Backend:** `rmnobarra/cable-force-backend:develop`
>
> **Imagem do Frontend:** `rmnobarra/cable-force-frontend:develop`
>
> **Variáveis de ambiente do Backend:**
> | Variável | Descrição | Exemplo |
> |----------|-----------|---------|
> | `REDIS_URL` | URL de conexão com o Redis | `redis://redis.cable-force.svc.cluster.local:6379` |
> | `PORT` | Porta em que o servidor escuta | `3000` |

### 🎯 Objetivo

Aplicar de forma autônoma todos os conceitos do curso para fazer o deploy completo do **Cable Force** — um jogo multiplayer em tempo real — em um cluster Kubernetes local, do zero até produção-ready.

Não há instruções passo a passo. Use o repositório, a documentação do curso e o que você aprendeu.

---

### 🏗️ Arquitetura

```
                    Internet
                       │
         http://cableforce.$GATEWAY_IP.nip.io
                       │
                  [Gateway API]
              (cloud-provider-kind)
                 /             \
        [Frontend]           [Backend]
    Phaser3 + nginx       Node.js + Socket.io
    port 80               port 3000
                               │
                           [Redis]
                       cache/state store
                           port 6379
```

---

### ✅ Capacidades Requeridas

#### Deploy da Aplicação

- [ ] Criar `Namespace` dedicado `cable-force`
- [ ] Criar `Gateway` (GatewayClass `cloud-provider-kind`) e aguardar IP ser atribuído
- [ ] Fazer deploy do `Redis` (Deployment + Service ClusterIP, porta 6379)
- [ ] Fazer deploy do `Backend` (Deployment com 2 réplicas, Service ClusterIP, porta 3000)
  - Configurar as variáveis de ambiente `REDIS_URL` e `PORT`
  - Adicionar `readinessProbe` e `livenessProbe` no endpoint `/health`
  - Configurar `lifecycle.preStop` e `terminationGracePeriodSeconds` para graceful shutdown
  - Usar estratégia `RollingUpdate` com `maxUnavailable: 0`
- [ ] Fazer deploy do `Frontend` (Deployment com 2 réplicas, Service ClusterIP, porta 80)
  - Adicionar `readinessProbe` no endpoint `/`
- [ ] Configurar `HTTPRoute` com roteamento split:
  - `/socket.io` → backend (WebSocket)
  - `/` → frontend
  - Hostname via `nip.io` (sem editar `/etc/hosts`)

#### Production-Ready

- [ ] Configurar **sticky sessions** no Service do backend (`sessionAffinity: ClientIP`, timeout de 1 hora) — necessário porque conexões WebSocket devem permanecer no mesmo pod durante a sessão de jogo
- [ ] Configurar **HPA** no backend (min 2, max 10 réplicas, target CPU 70%)
  - Scale up: máximo 2 pods por vez, janela de 60s
  - Scale down conservador: máximo 1 pod por vez, janela de 600s
- [ ] Configurar **PodDisruptionBudget** para backend e frontend (`minAvailable: 1`)
- [ ] Aplicar **ResourceQuota** no namespace:
  - Requests: 2 CPU, 2Gi memória
  - Limits: 4 CPU, 4Gi memória
  - Máximo de 20 pods

---

# 📚 REFERÊNCIAS E RECURSOS

## Documentação Oficial
- [kubernetes.io/docs](https://kubernetes.io/docs) — Documentação principal
- [kubectl Cheat Sheet](https://kubernetes.io/docs/reference/kubectl/cheatsheet/) — Referência rápida
- [K8s API Reference](https://kubernetes.io/docs/reference/kubernetes-api/) — Spec completa de cada recurso

## Ferramentas Recomendadas
- **k9s** — Interface TUI para navegar no cluster
- **kubectx/kubens** — Troca rápida de contexto e namespace
- **stern** — Logs de múltiplos pods simultâneos
- **kube-score** — Análise estática de manifests
- **Lens** — IDE visual para Kubernetes
- **Velero** — Backup e restore

## Instalação das Ferramentas

```bash
# k9s
brew install k9s    # macOS
# ou: https://github.com/derailed/k9s/releases

# kubectx + kubens
brew install kubectx

# stern
brew install stern
# Uso: stern -l app=nginx -n default

# kube-score
brew install kube-score
# Análise: kubectl get deployment nginx-alpine -o yaml | kube-score score -
```

---
