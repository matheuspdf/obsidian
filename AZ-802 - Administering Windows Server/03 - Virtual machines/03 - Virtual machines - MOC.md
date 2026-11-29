---
tipo: moc
dominio: VMs
tags:
  - az802
  - dominio/vms
  - tipo/moc
status: nao-iniciado
---

# 03 · Manage virtual machines — MOC

**Peso: 10–15%**

## Objetivos oficiais

### Manage Hyper-V and guest VM
- [ ] Enable **Enhanced Session Mode**
- [ ] Manage VMs remotely with **PowerShell**, **PowerShell Direct** and **SSH Direct** (Linux guests)
- [ ] Enable **nested virtualization**
- [ ] Configure **VM memory** settings (static, dynamic, smart paging)
- [ ] Configure **integration services**
- [ ] Configure **device assignment** (DDA)
- [ ] Configure **GPU partitioning (GPU-P)**
- [ ] Manage **VM checkpoints**
- [ ] Implement **high availability** for Hyper-V VMs
- [ ] Manage Hyper-V **virtual hard disks** (VHD/VHDX, fixed/dynamic, differencing)
- [ ] Configure Hyper-V **network adapter**
- [ ] Configure **NIC teaming** on host and VM
- [ ] Configure **Hyper-V Virtual Switch**
- [ ] Configure **Hyper-V Replica**

### Manage Windows Server VMs in Azure
- [ ] Manage **storage** for Windows Server VMs in Azure
- [ ] Manage capacity: **resizing** and **VM scale sets**
- [ ] Manage **availability sets and zones**
- [ ] Manage **JIT VM access** and **Azure Bastion**
- [ ] Manage Azure VM **network configuration**

## Aulas

| Aula | Status |
|------|:------:|
| Configure and manage Hyper-V | ⬜ |
| Configure and manage Hyper-V virtual machines | ⬜ |
| Plan and deploy Windows Server IaaS VMs | ⬜ |
| Secure Hyper-V workloads (guarded fabric / shielded VM) | ⬜ |
| Implement scale and HA with Windows Server VMs | ⬜ |

## Números que caem na prova

| Item | Valor |
|------|-------|
| Geração 1 × Geração 2 | Gen2 = UEFI, boot seguro, sem legado; Gen1 = BIOS |
| Checkpoint padrão × produção | padrão = estado da memória salvo; produção = usa VSS, aware de AD |
| vSwitch: External / Internal / Private | externo = rede física; interno = host + VMs; privado = só VMs |
| Live migration | mover VM ligada; storage migration = mover só o disco |
| Bastion | acesso RDP/SSH **pelo portal**, sem IP público |
| JIT | abre a porta NSG sob demanda, por tempo limitado |

## Labs

- [ ] Criar vSwitch externo + VM Gen2 e testar Enhanced Session Mode
- [ ] PowerShell Direct em VM (sem rede)
- [ ] Checkpoint de produção e restore
- [ ] Configurar Bastion + JIT em uma VM Azure

---
Índice: [[00 - AZ-802 - MOC]]
