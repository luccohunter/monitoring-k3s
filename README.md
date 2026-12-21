# monitoring-k3s

<img width="1920" height="1200" alt="image" src="https://github.com/user-attachments/assets/325427d3-9c59-423b-a824-5a5202e1c8b5" />



Stack de monitoramento em Kubernetes (k3s): Grafana, Zabbix 8
(PostgreSQL + Server + Web) e Oxidized, com Ingress (Traefik)
e acesso NodePort.

## 1. Instalar o k3s

Numa máquina Linux limpa (testado em Ubuntu Server LTS,
2 vCPU, 4 GB de RAM, 20 GB de disco):

    curl -sfL https://get.k3s.io | sh -

Conferir se o nó subiu:

    sudo k3s kubectl get nodes

O nó tem que aparecer como `Ready`. O k3s já traz o Traefik
como controlador de Ingress e o provisionador de volumes
local-path, então não precisa instalar mais nada.

Para usar o `kubectl` sem `sudo`:

    mkdir -p ~/.kube
    sudo cp /etc/rancher/k3s/k3s.yaml ~/.kube/config
    sudo chown $(id -u):$(id -g) ~/.kube/config

## 2. Clonar este repositório

    git clone https://github.com/luccohunter/monitoring-k3s.git
    cd monitoring-k3s

## 3. Criar o namespace e os segredos

As senhas não vão para o Git. Criar no cluster, antes de
aplicar os manifestos:

    kubectl create namespace monitoring
    kubectl -n monitoring create secret generic grafana-admin --from-literal=password='SUA-SENHA'
    kubectl -n monitoring create secret generic zabbix-db --from-literal=password='SUA-SENHA'

Trocar `SUA-SENHA` pela senha real de cada serviço. O Grafana
usa a do `grafana-admin` como senha do usuário `admin`; o
Zabbix usa a do `zabbix-db` no PostgreSQL, no Server e no Web.

## 4. Deploy

Aplicar na ordem: banco antes do Zabbix Server e do Web.

    kubectl apply -f grafana.yaml
    kubectl apply -f zabbix-db.yaml
    kubectl apply -f zabbix-server.yaml
    kubectl apply -f zabbix-web.yaml
    kubectl apply -f oxidized.yaml
    kubectl apply -f ingress.yaml

Conferir se todos os Pods subiram:

    kubectl -n monitoring get pods

Todos têm que ficar `1/1 Running`. Na primeira subida as
imagens são baixadas, então pode levar alguns minutos.

## 5. Acesso

Pelo IP do nó, nas portas NodePort:

- Grafana: http://IP_DO_NO:30080 (usuário `admin`)
- Zabbix: http://IP_DO_NO:30081 (usuário `Admin`, senha `zabbix`
  na primeira vez — trocar no primeiro acesso)
- Oxidized: http://IP_DO_NO:30082

O IP do nó é o IP da máquina na rede (`hostname -I` mostra).
Também existe o Ingress com os nomes `grafana.lab.internal`,
`zabbix.lab.internal` e `oxidized.lab.internal`, para quem
preferir acessar por nome via DNS ou arquivo `hosts`.

## Oxidized: onde editar a configuração e os equipamentos

A configuração do Oxidized e a lista de equipamentos ficam no
ConfigMap dentro do `oxidized.yaml`, nos dois campos que são
editados com frequência:

- `config`: usuário, senha, modelo padrão, intervalo de coleta
  e o restante da configuração do Oxidized.
- `router.db`: a lista de equipamentos, um por linha, no
  formato `name:ip:modelo:grupo:port`. Exemplo:
  `MIKROTIK-EXEMPLO:192.168.1.10:routeros:mikrotik:22`. O nome precisa resolver no DNS ou
  ser um IP — nome que não resolve faz o Oxidized descartar o
  equipamento e, se a lista ficar vazia, ele nem sobe.

Para mudar qualquer um dos dois: editar o `oxidized.yaml`,
aplicar e reiniciar o Pod para reler o ConfigMap:

    kubectl apply -f oxidized.yaml
    kubectl -n monitoring rollout restart deploy/oxidized

Os backups de configuração coletados ficam no volume
`oxidized-data` (PVC de 1 Gi), num repositório Git interno —
sobrevivem à recriação do Pod.

Atenção: hoje a senha dos equipamentos fica no campo `config`
do ConfigMap. Não usar senha real de cliente sem antes mover
para um Secret.

## Estrutura dos manifestos

- `grafana.yaml` — PVC, Deployment e Service do Grafana
- `zabbix-db.yaml` — PVC, Deployment e Service do PostgreSQL
- `zabbix-server.yaml` — Deployment e Service do Zabbix Server
- `zabbix-web.yaml` — Deployment e Service do Zabbix Web
- `oxidized.yaml` — ConfigMap, PVC, Deployment e Service do Oxidized
- `ingress.yaml` — regras de nome para os três serviços web


## Integração Grafana → Zabbix

O plugin da fonte de dados do Zabbix já vem instalado no
Grafana. Para configurar: Connections → Data sources →
alexanderzobnin-zabbix-datasource.

Na URL, usar o nome interno do Service do Zabbix Web —
o Grafana roda dentro do cluster e alcança o Zabbix pelo
nome, não pelo IP do nó nem por localhost:

    http://zabbix-web:8080/api_jsonrpc.php

Depois preencher o usuário e a senha do Zabbix (na primeira
vez, usuário `Admin`, senha `zabbix`) e clicar em
**Save & test**. A resposta de sucesso confirma que o
Grafana alcançou a API do Zabbix.
