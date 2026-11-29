---
tipo: moc
dominio: Storage
tags:
  - az802
  - dominio/storage
  - tipo/moc
status: nao-iniciado
---

# 05 · Manage storage and file services — MOC

**Peso: 15–20%** · *Segundo maior domínio. Muito nome de recurso parecido.*

## Objetivos oficiais

### Azure Files
- [ ] Create and manage **Azure file shares**
- [ ] Manage **permissions** for Azure file shares
- [ ] Configure and manage **Azure File Sync**
- [ ] Monitor Azure File Sync
- [ ] Migrate **DFS → Azure File Sync**
- [ ] Migrate from file shares to Azure Files

### Windows Server file shares
- [ ] Configure **access** to Windows Server file shares
- [ ] Configure **FSRM** (File Server Resource Manager)
- [ ] Implement and configure **DFS** (Namespace + Replication)
- [ ] Configure **SMB over QUIC**
- [ ] Configure **SMB settings** and management

### Windows Server storage
- [ ] Configure **disks and volumes**
- [ ] Configure and manage **Storage Spaces**
- [ ] Implement and manage **Storage Spaces Direct (S2D)**
- [ ] Configure and manage **Storage Replica**
- [ ] Configure **Data Deduplication**
- [ ] Configure **SMB Direct** (SMB over RDMA)
- [ ] Configure **Storage QoS**
- [ ] Select and configure file systems: **NTFS** and **ReFS**
- [ ] Configure and manage **iSCSI**
- [ ] Manage **BitLocker Drive Encryption**
- [ ] Manage and **recover encrypted volumes**

## Aulas

| Aula | Status |
|------|:------:|
| Implement a hybrid file server infrastructure (Azure Files + File Sync) | ⬜ |
| Manage Windows Server file servers (SMB, FSRM, DFS, VSS) | ⬜ |
| Implement Storage Spaces and Storage Spaces Direct | ⬜ |
| Implement Windows Server Data Deduplication | ⬜ |
| Implement Windows Server iSCSI | ⬜ |
| Implement Storage Replica | ⬜ |

## Matriz de confusão (decore esta)

| Recurso | Resolve | Escala |
|---------|---------|--------|
| **Storage Spaces** | pool de discos + disco virtual com resiliência (mirror/parity) | um servidor ou cluster |
| **Storage Spaces Direct** | pool usando discos **locais de vários servidores** | cluster, hyperconverged |
| **Storage Replica** | replicação **síncrona/assíncrona** de volume entre servidores/clusters | DR / HA entre sites |
| **DFS Namespace** | um nome único para vários compartilhamentos | organização lógica |
| **DFSR** | replicação de arquivos (multimaster) | WAN, sucursais |
| **Azure File Sync** | cache local de um Azure file share + cloud tiering | substitui DFSR em cenário híbrido |
| **iSCSI** | disco via rede (bloco) | SAN barato |
| **SMB Direct (RDMA)** | SMB com baixa latência e pouco CPU | storage de alta performance |

> [!warning] Pegadinhas
> - **ReFS** não faz boot; **NTFS** faz. ReFS é para volume de dados/backup (integridade, tamanho).
> - **DFS-R não é backup.** Não replique o que você não consegue restaurar.
> - **Cloud tiering** mantém o arquivo "fantasma" local e o conteúdo no Azure.
> - **SMB over QUIC** usa **UDP 443** — passa por firewall sem VPN, mas exige certificado.

## Labs

- [ ] Criar pool + disco virtual com mirror e simular falha de disco
- [ ] Publicar namespace DFS + replicação entre dois servidores
- [ ] Azure File Sync com cloud tiering (política de 20%)
- [ ] Habilitar BitLocker em volume de dados e recuperar com a chave

---
Índice: [[00 - AZ-802 - MOC]]
