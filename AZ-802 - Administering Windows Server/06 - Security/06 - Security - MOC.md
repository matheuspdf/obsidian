---
tipo: moc
dominio: Segurança
tags:
  - az802
  - dominio/seguranca
  - tipo/moc
status: nao-iniciado
---

# 06 · Secure Windows Server infrastructure — MOC

**Peso: 10–15%** · *No AZ-800 antigo esse assunto era periférico. Agora é obrigatório.*

## Objetivos oficiais

### Secure the Windows Server OS
- [ ] Configure and manage **exploit protection**
- [ ] Configure and manage **Application Control for Windows** (WDAC / AppLocker)
- [ ] Configure and manage **Credential Guard**
- [ ] Configure **Microsoft Defender SmartScreen**
- [ ] Implement OS security by using **Group Policies**
- [ ] Manage the Windows Server security baseline by using **OSConfig**
- [ ] Implement **Windows LAPS**
- [ ] Configure and manage **Defender for Servers**
- [ ] Manage **Windows Firewall**, including **connection security rules**

### Secure AD DS
- [ ] Configure **password policies** (incl. fine-grained)
- [ ] Implement **Microsoft Entra Password Protection** for AD DS
- [ ] Manage **Protected Users**
- [ ] **Harden domain controllers**
- [ ] **Restrict access** to domain controllers
- [ ] Configure security options for **user accounts**
- [ ] Configure security options for **built-in administrative groups**
- [ ] Manage **AD delegation**
- [ ] Manage **authentication protocols and methods**

## Aulas

| Aula | Status |
|------|:------:|
| Hardening Windows Server (LAPS, PAW, DC security, Security Compliance Toolkit, SMB) | ⬜ |
| Manage Microsoft Defender (Endpoint / for Servers) | ⬜ |
| Windows Defender Application Control e Firewall avançado | ⬜ |
| Manage security in Active Directory (Protected Users, service accounts) | ⬜ |
| Identity and access controls (benchmark, passwordless, Conditional Access) | ⬜ |
| Security monitoring and governance (Defender for Cloud, Azure Policy, OSConfig) | ⬜ |

## Os 4 conceitos que mais caem

| Controle | O que faz | Frase de prova |
|----------|-----------|----------------|
| **LAPS** | rotaciona a senha do Administrator **local** e guarda no AD/Entra | "senha única por máquina, sem planilha" |
| **Credential Guard** | isola segredos (NTLM/Kerberos) em VBS | "protege contra pass-the-hash" |
| **WDAC** | só executa binário **assinado/autorizado** | "application control" |
| **Protected Users** | impede NTLM, delegação, cache de credencial | "grupo de alto privilégio, sem downgrade" |

> [!warning] Pegadinhas
> - **LAPS** resolve senha **local**. Não resolve conta de domínio.
> - **Entra Password Protection** é lista de senhas proibidas — não é MFA.
> - **Protected Users** não pode ser usado em conta de serviço.
> - **OSConfig** aplica baseline via **Azure Policy / machine configuration**, não via GPO local.

## Labs

- [ ] Habilitar Windows LAPS e ver a senha no AD
- [ ] Criar GPO de hardening com o Security Compliance Toolkit
- [ ] Bloquear um app com WDAC em modo audit e depois enforced
- [ ] Configurar connection security rule no Windows Firewall (IPsec)

---
Índice: [[00 - AZ-802 - MOC]]
