---
tipo: moc
dominio: AD DS
tags:
  - az802
  - dominio/ad-ds
  - tipo/moc
status: estudando
---

# 01 · Deploy and manage AD DS — MOC

**Peso no exame: 20–25%** (o maior domínio)

> [!info] Fonte oficial
> [Study guide — Deploy and manage AD DS](https://learn.microsoft.com/credentials/certifications/resources/study-guides/az-802#deploy-and-manage-ad-ds-2025)

## Objetivos oficiais (checklist)

### Deploy and manage AD DS domain controllers
- [ ] Deploy and manage domain controllers locally
- [ ] Deploy and manage domain controllers in Azure
- [ ] Deploy Read-Only Domain Controllers (RODCs)
- [ ] Manage account security on an RODC
- [ ] Manage and troubleshoot FSMO roles

### Configure and manage multi-site, multi-domain, multi-forest
- [ ] Configure domain and forest trust relationships
- [ ] Configure and manage AD DS sites
- [ ] Configure and manage AD DS replication

### Create and manage AD DS security principals
- [ ] Create and manage AD DS users and groups
- [ ] Manage users and groups in multi-domain / multi-forest
- [ ] Select and manage service accounts

### Manage Windows Server by using domain-based Group Policy
- [ ] Implement Group Policy
- [ ] Implement Group Policy preferences

## Aulas

| # | Aula | Nota | Status |
|---|------|------|:------:|
| 01 | Introduction to AD DS | [[Aula 01 - Introduction to AD DS]] | 🟡 |
| 02 | Manage AD DS domain controllers and FSMO roles | — | ⬜ |
| 03 | Implement Group Policy Objects | — | ⬜ |
| 04 | Manage advanced features of AD DS | — | ⬜ |
| 05 | Implement hybrid identity with Windows Server *(extra do curso)* | — | ⬜ |
| 06 | Deploy and manage AD DS in Azure *(extra do curso)* | — | ⬜ |

> [!note] Por que "extra do curso"
> Entra Connect, Entra Domain Services e DC em Azure VM aparecem no curso AZ-800, mas o guia do AZ-802 só cita "domain controllers in Azure". Estude — é conteúdo real e cai na prática — mas não é o foco do objetivo.

## Conceitos deste domínio

- [[AD DS]]
- [[Floresta e domínio]]
- [[Unidade Organizacional (OU)]]
- [[Controlador de domínio]]
- [[FSMO]] *(criar na aula 02)*
- [[GPO]] *(criar na aula 03)*
- [[Trust (relação de confiança)]] *(criar na aula 04)*

## Labs

- [ ] Promover um DC novo em Server Core (`Install-ADDSDomainController`)
- [ ] Transferir/sequestrar uma função FSMO
- [ ] Criar GPO e testar precedência (herança + filtro de segurança)

## Perguntas de revisão

→ [[01 - AD DS - Perguntas]]

---
Índice: [[00 - AZ-802 - MOC]]
