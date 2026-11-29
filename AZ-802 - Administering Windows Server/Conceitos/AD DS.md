---
tipo: conceito
dominio: AD DS
tags:
  - az802
  - dominio/ad-ds
  - tipo/conceito
status: estudando
---

# AD DS

**Active Directory Domain Services** — o serviço de diretório do Windows Server.

## Definição

Banco de dados **hierárquico, replicado e consultável** que armazena objetos de uma rede (usuários, grupos, computadores, servidores, impressoras) e suas propriedades, e que fornece **autenticação**, **autorização** e **aplicação de política** para o domínio.

## O que ele entrega

| Capacidade | Como |
|-----------|------|
| Autenticação centralizada | Kerberos (padrão) e NTLM (legado) |
| Autorização | grupos, ACLs, delegação de controle |
| Administração centralizada | um objeto, criado uma vez, vale no domínio todo |
| Política | GPO aplicada por site, domínio ou OU |
| Consulta | LDAP (389/636) |
| Localização de serviço | registros SRV no DNS |

## Partes que você precisa saber separar

- **Estrutura lógica**: forest → tree → domain → OU
- **Estrutura física**: DC, site, site link, replicação
- **Partições**: Schema · Configuration · Domain (+ aplicação/DFSR)
- **Papéis FSMO**: 5 operações de dono único → [[FSMO]]

## Pré-requisitos e dependências

- **DNS** é obrigatório e deve apontar para o DC (registros `_ldap._tcp`, `_kerberos._tcp`).
- Portas: 53 (DNS), 88 (Kerberos), 389/636 (LDAP/LDAPS), 445 (SMB/SYSVOL), 3268/3269 (global catalog), 123 (NTP).
- Tempo sincronizado (o Kerberos tolera 5 min de diferença, por padrão).

## AD DS × Entra ID

| | AD DS | Entra ID |
|---|---|---|
| Local | on-premises / IaaS | nuvem |
| Auth | Kerberos, NTLM | SAML, OAuth 2.0, OpenID Connect |
| Consulta | LDAP | REST/Graph |
| OU e GPO | sim | não (grupos e papéis) |

## Pegadinha de prova

- AD DS **não é** um "servidor": é uma **role** que transforma um servidor em DC.
- **AD LDS** é outro produto (diretório sem domínio, para aplicação).
- **Entra Domain Services** é AD DS gerenciado, não é o mesmo produto.

## Onde apareceu

- [[Aula 01 - Introduction to AD DS]]
- `AZ-104/módulo 1 - identity solutions.md` (comparação com Entra ID)
