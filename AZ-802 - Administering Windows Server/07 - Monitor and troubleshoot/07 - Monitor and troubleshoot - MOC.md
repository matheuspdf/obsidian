---
tipo: moc
dominio: Monitor
tags:
  - az802
  - dominio/monitor
  - tipo/moc
status: nao-iniciado
---

# 07 · Monitor and troubleshoot Windows Server environments — MOC

**Peso: 15–20%** · *O domínio mais "prático". Quem fez lab acerta; quem só leu, chuta.*

## Objetivos oficiais

### Monitor with Windows Server tools and Azure services
- [ ] Monitor by using **Performance Monitor**
- [ ] Create and configure **data collector sets**
- [ ] Monitor servers and configure alerts with **Windows Admin Center**
- [ ] Analyze with **System Insights**
- [ ] Manage **event logs**
- [ ] Configure **data collection rules (DCR)** for Azure Monitor
- [ ] Create **alerts**
- [ ] Monitor Azure VMs performance with **VM Insights**

### Troubleshoot Windows Server
- [ ] Connectivity · Name resolution · Windows Update · Time service
- [ ] Performance · VM and Azure Arc extension issues
- [ ] Disk encryption · Storage

### Troubleshoot Active Directory
- [ ] Restore objects from **AD Recycle Bin**
- [ ] Recover AD database with **DSRM**
- [ ] Recover **SYSVOL**
- [ ] Troubleshoot **AD replication**
- [ ] Troubleshoot on-premises AD
- [ ] Troubleshoot **Kerberos** and authentication
- [ ] Troubleshoot **secure channel** / computer account trust

## Aulas

| Aula | Status |
|------|:------:|
| Monitor Windows Server performance (PerfMon, Resource/Reliability Monitor, DCS) | ⬜ |
| Manage and monitor event logs (custom views, subscriptions) | ⬜ |
| Monitor IaaS VMs and hybrid instances (Azure Monitor, VM Insights, DCR) | ⬜ |
| Troubleshoot on-prem and hybrid networking (DHCP, DNS, IP, rota, Packet Monitor, Network Watcher) | ⬜ |
| Troubleshoot Windows Server VMs in Azure + Windows Update | ⬜ |
| Troubleshoot Active Directory (Recycle Bin, DSRM, SYSVOL, replicação, Kerberos, secure channel) | ⬜ |

## Kit de ferramentas por sintoma

| Sintoma | Primeira ferramenta |
|---------|---------------------|
| "Está lento" | Performance Monitor / Resource Monitor / Task Manager |
| "Não resolve nome" | `nslookup`, `ipconfig /displaydns`, `Get-DnsClientCache` |
| "Não pega IP" | `ipconfig /all`, logs do DHCP, `Get-DhcpServerv4Lease` |
| "Não autentica / acesso negado" | `nltest /sc_query`, `klist`, logs de Kerberos |
| "Replicação quebrada" | `repadmin /replsummary`, `dcdiag /test:replications` |
| "Usuário apagado por engano" | AD Recycle Bin (`Get-ADObject -Filter ... -IncludeDeletedObjects`) |
| "AD não sobe" | DSRM (`ntdsutil`) |
| "Hora errada" | `w32tm /query /status`, `w32tm /resync` |
| "Rede estranha na VM Azure" | Network Watcher (IP flow verify, connection troubleshoot) |
| "Disco criptografado não abre" | `manage-bde -status`, recovery password |

## Labs

- [ ] Criar data collector set de performance + alerta
- [ ] Apagar um usuário e restaurar pelo Recycle Bin
- [ ] Quebrar a replicação de propósito e diagnosticar com `repadmin`
- [ ] Resetar senha de conta de computador (secure channel) e validar

---
Índice: [[00 - AZ-802 - MOC]]
