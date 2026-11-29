---
tipo: moc
dominio: Rede
tags:
  - az802
  - dominio/rede
  - tipo/moc
status: nao-iniciado
---

# 04 · On-premises and hybrid networking — MOC

**Peso: 10–15%** · *Poucos itens, muita profundidade. Aqui não existe "mais ou menos DNS".*

## Objetivos oficiais

### Name resolution (on-prem + hybrid)
- [ ] Integrate **DNS with AD DS**
- [ ] Create and manage **DNS zones and records**
- [ ] Configure **forwarders** and **conditional forwarders**
- [ ] Configure **DNS name resolution in a hybrid environment**
- [ ] Implement **DNS policies**
- [ ] Implement **DNSSEC**

### IP addressing
- [ ] Implement and configure the **DHCP server role**
- [ ] Troubleshoot IP addressing in hybrid environments
- [ ] Create and manage **DHCP scopes**
- [ ] Create **IP reservations**
- [ ] Implement **high availability for DHCP** (failover / load balance)

## Aulas

| Aula | Status |
|------|:------:|
| Implement Windows Server DNS | ⬜ |
| Implement DNS for Windows Server IaaS VMs | ⬜ |
| Secure Windows Server DNS (policies, DNSSEC) | ⬜ |
| Deploy and manage DHCP | ⬜ |

## O que decorar

| Registro | Uso |
|----------|-----|
| **A** | nome → IPv4 |
| **AAAA** | nome → IPv6 |
| **CNAME** | alias → outro nome |
| **MX** | servidor de e-mail |
| **PTR** | IP → nome (zona reversa) |
| **SRV** | localização de serviço (DC, Kerberos) |
| **TXT** | texto livre (SPF, verificação) |

| Zona | Característica |
|------|----------------|
| **Primary** | gravável |
| **Secondary** | cópia somente leitura, transferência de zona |
| **Stub** | só os registros essenciais de outra zona |
| **AD-integrated** | replicada pelo AD, replicação multimaster, secure dynamic updates |

> [!warning] Erros que a prova cobra
> - Cliente com DNS apontando para o **roteador** em vez do DC → não acha o DC (SRV).
> - **Conditional forwarder** é para um domínio específico; **forwarder** é para tudo.
> - Zona AD-integrada **elimina** a necessidade de transferência de zona entre DCs.

## Labs

- [ ] Criar zona direta e reversa integrada ao AD + registro PTR automático
- [ ] Conditional forwarder entre duas florestas de lab
- [ ] DHCP failover em modo load balance
- [ ] Reserva DHCP por MAC + verificação no `ipconfig /all`

---
Índice: [[00 - AZ-802 - MOC]]
