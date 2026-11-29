---
tipo: guia
tags:
  - az802
  - tipo/guia
---

# O que mudou de AZ-800 (+AZ-801) para AZ-802

> [!info] Resumo em uma frase
> O AZ-802 **fundiu** AZ-800 e AZ-801 em um exame só, **cortou** o que era de nicho (HA, DR, migração, containers) e **adicionou** gestão moderna (Azure Arc, Update Manager, Monitor), segurança mais concreta (LAPS, OSConfig, Defender for Servers, Entra Password Protection) e novidades de storage/rede (SMB over QUIC, GPU partitioning).

## Comparação de domínios

| AZ-800 (antigo) | Peso | AZ-802 (novo) | Peso |
|---|:--:|---|:--:|
| Deploy/manage AD DS in on-prem and cloud | 30–35% | Deploy and manage AD DS | 20–25% |
| Manage Windows Servers and workloads in hybrid | 10–15% | Manage Windows Server instances and workloads in a hybrid environment | 10–15% |
| Manage VMs and containers | 15–20% | Manage virtual machines | 10–15% |
| On-premises and hybrid networking | 15–20% | On-premises and hybrid networking | 10–15% |
| Manage storage and file services | 15–20% | Storage and file services | 15–20% |
| *(AZ-801)* Secure Windows Server | 25–30% | Secure Windows Server infrastructure | 10–15% |
| *(AZ-801)* HA / DR / Migrate | 40–50% | ❌ **removido** | — |
| *(AZ-801)* Monitor and troubleshoot | 20–25% | Monitor and troubleshoot | 15–20% |

## Saiu do escopo (estude leve, só pra entender contexto)

- **Failover Clustering / alta disponibilidade de cluster** (sobrou só "HA para VMs Hyper-V" e "HA para DHCP")
- **Disaster Recovery** (Azure Site Recovery, Backup) — fora do guia
- **Migrate servers and workloads** (Storage Migration Service, Azure Migrate) — sobrou só "migrar DFS → Azure File Sync" e "migrar file shares → Azure Files"
- **Containers / Kubernetes no Windows Server** (o AZ-800 cobrava; o AZ-802 não lista)
- **IPAM** e **Remote Access / Web Application Proxy**
- **WSUS como implantação completa** (sobrou "troubleshoot Windows Update")

> [!tip] O que isso significa pro seu curso TFTEC
> Se a aula entrar em clustering, ASR ou Storage Migration Service, assista, entenda o conceito em 10 minutos e **não gaste tarde fazendo lab**. Marque a nota com `#fora-do-escopo` pra não revisar à toa. Quando a TFTEC atualizar pro AZ-802, essas aulas devem sumir.

## Entrou / ganhou peso

| Tema | Onde cai | Por que importa |
|------|----------|-----------------|
| **Azure Arc-enabled servers** | Domínio 2 | Gerenciar servidor fora do Azure como se fosse Azure |
| **Azure Update Manager** | Domínio 2 | Substituiu boa parte do WSUS na nuvem |
| **Azure Automation runbooks** | Domínio 2 | Automação de tarefa recorrente |
| **Machine configuration / OSConfig baseline** | Domínios 2 e 6 | Baseline de segurança do SO via Azure Policy (guest configuration) |
| **Windows LAPS** | Domínio 6 | Senha do Administrator local rotacionada e no Entra ID |
| **Microsoft Entra Password Protection** | Domínio 6 | Lista de senhas proibidas on-prem, vinda da nuvem |
| **Defender for Servers** | Domínio 6 | Proteção de carga de trabalho híbrida |
| **SMB over QUIC** | Domínio 5 | SMB sem VPN, sobre 443/UDP |
| **BitLocker (gestão e recuperação)** | Domínio 5 | Criptografia de volume deixa de ser "extra" |
| **GPU partitioning (GPU-P)** | Domínio 3 | Várias VMs dividindo uma GPU física |
| **VM Insights + Data Collection Rules** | Domínio 7 | Monitoramento de VM no Azure Monitor |
| **DNS policies e DNSSEC** | Domínio 4 | Segurança e controle de resposta DNS |

## Consequência prática

1. **Seu caderno vale.** Nada do que você estudar de AD DS, DNS, DHCP, storage, Hyper-V e segurança fica obsoleto.
2. **A prova agora é em inglês.** Comece a usar o termo técnico em inglês nas notas (ex: *Read-Only Domain Controller (RODC)*), com tradução entre parênteses na primeira vez.
3. **A prova é só uma.** Não existe mais "passar no AZ-800 e depois no AZ-801" — o estudo precisa ser completo, não em duas ondas.
4. **Segurança e monitoramento somam 25–35%.** No AZ-800 antigo esses temas eram periféricos. Agora não são.

---
Índice: [[00 - AZ-802 - MOC]]
