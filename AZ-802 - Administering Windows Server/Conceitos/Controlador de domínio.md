---
tipo: conceito
dominio: AD DS
tags:
  - az802
  - dominio/ad-ds
  - tipo/conceito
status: estudando
---

# Controlador de domínio

**Domain Controller (DC)** — servidor que executa a role AD DS e hospeda uma cópia do diretório.

## O que ele faz

- **Autentica** usuários e computadores (Kerberos / NTLM)
- **Autoriza** acesso a recursos do domínio
- **Replica** o banco com os outros DCs
- **Registra** serviços no DNS (SRV) para ser encontrado
- **Publica** e distribui GPOs via SYSVOL

## O que ele guarda

| Item | Onde |
|------|------|
| Banco do diretório | `C:\Windows\NTDS\ntds.dit` |
| Logs de transação | `C:\Windows\NTDS\*.log` |
| SYSVOL (GPO + scripts) | `C:\Windows\SYSVOL\sysvol` |
| Registros DNS do domínio | zona integrada ao AD (opcional, recomendado) |

## Tipos

| Tipo | Uso |
|------|-----|
| **DC gravável** | operação normal |
| **RODC** (Read-Only Domain Controller) | filial sem segurança física. Replicação **unidirecional**, sem cache de senha por padrão, filtro de atributos e *Password Replication Policy* |
| **Global catalog server** | DC que também hospeda o GC (por padrão, todo DC é GC, exceto em cenários específicos) |

> [!warning] Pegadinha
> RODC **não** é "DC de backup". Ele autentica, mas **não** aceita alteração de senha local sem encaminhar para um DC gravável, e **não** guarda hash de senha de usuário por padrão (a menos que a senha seja autorizada na PRP).

## Boas práticas que caem em prova

- Mínimo de **2 DCs** por domínio (tolerância a falha).
- DC **não** deve acumular outras roles pesadas (Hyper-V, file server) por questão de segurança e performance.
- **Não** restaurar DC por snapshot de VM sem entender USN rollback → [[Replicação do AD DS]].
- Sincronização de tempo: o DC com a role **PDC Emulator** é a referência de tempo do domínio.

## Diagnóstico

```powershell
dcdiag /v
repadmin /replsummary
Get-ADDomainController -Filter *
nltest /dsgetdc:contoso.com
netdom query fsmo
```

## Onde apareceu

- [[Aula 01 - Introduction to AD DS]]
- Próxima: manejo de DCs e FSMO (aula 02)
