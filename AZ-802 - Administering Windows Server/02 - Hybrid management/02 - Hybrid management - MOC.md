---
tipo: moc
dominio: Híbrido
tags:
  - az802
  - dominio/hibrido
  - tipo/moc
status: nao-iniciado
---

# 02 · Manage Windows Server instances and workloads in a hybrid environment — MOC

**Peso: 10–15%** · *O domínio mais "novo" — é aqui que o AZ-802 mais mudou.*

## Objetivos oficiais

### Remote management of Windows Server instances
- [ ] Deploy and manage **Windows Admin Center** on-premises and in the Azure portal
- [ ] Configure remote management with **PowerShell**, including **double-hop** and **JEA**
- [ ] Configure and manage remote **SSH**
- [ ] Configure and manage **remote desktop** access

### Manage instances and workloads using Azure services
- [ ] Implement **Azure Arc–enabled Windows Server** instances
- [ ] Implement **device configuration using Azure Arc** (machine configuration / Azure Policy)
- [ ] Deploy Azure services with **VM extensions** on non-Azure machines
- [ ] Manage updates using **Azure Update Manager**
- [ ] Create and run **Azure Automation runbooks**

## Aulas

| Aula | Status |
|------|:------:|
| Windows Server administration tools (WAC, Server Manager, RSAT) | ⬜ |
| PowerShell remoting, JEA e secure administration | ⬜ |
| Manage hybrid workloads with Azure Arc | ⬜ |
| Manage Azure updates (Update Manager) | ⬜ |
| Automate configuration (machine config, extensions, runbooks) | ⬜ |

## Por que esse domínio derruba gente

- **Double-hop** é pergunta garantida: credencial não atravessa duas máquinas por padrão (sem CredSSP, Kerberos delegation ou JEA).
- **Arc ≠ agente de monitoramento.** Arc dá *identidade ao servidor fora do Azure*; o resto (Update Manager, Monitor, Policy) vem em cima.
- **JEA** confunde com "rodar como admin": JEA **restringe** o que o usuário pode executar em uma sessão.

## Labs

- [ ] Configurar PowerShell remoting e reproduzir o erro de double-hop
- [ ] Criar endpoint JEA com role capability
- [ ] Onboard de uma VM on-prem no Azure Arc
- [ ] Criar schedule de update no Update Manager

## Conceitos

- [[WinRM e PowerShell Remoting]]
- [[JEA (Just Enough Administration)]]
- [[Azure Arc]]
- [[Azure Update Manager]]

---
Índice: [[00 - AZ-802 - MOC]]
