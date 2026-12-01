---
tipo: aula
dominio: AD DS
modulo: 01
aula: 01
status: estudando
tags:
  - az800
  - dominio/ad-ds
  - tipo/aula
fonte: https://learn.microsoft.com/training/modules/introduction-to-ad-ds/
---

# Aula 01 — Introduction to AD DS

> [!info] Objetivos da aula (MS Learn)
> - Descrever o que é o AD DS e qual problema ele resolve
> - Diferenciar **forest**, **domain**, **tree** e **OU**
> - Identificar os componentes: **domain controller**, **global catalog**, **schema**, **FSMO**
> - Comparar as opções de implantação (on-premises, Azure IaaS, Entra Domain Services)

> [!pencil] Minhas anotações
> O AD DS é um serviço de diretório feito para centralizar todas as identidades na estrutura de redes, seja senhas, usuários, computadores etc.
> Ele é composto por componentes físicos e lógicos. Entre os componentes lógicos estão as partições, Schemas, domínios, árvores de domínio, florestas, sites, OUs e Containers.
> Dentro dos componentes físicos estão os Domain controllers, Data stores, Global catalog servers e o RODCs. (Ready only domain controller)
> A floresta é a estrutura máxima do AD. Dentro desta floresta, eu posso criar os meus domínios. Caso eu abra uma filial em outro país, por exemplo, posso criar um novo domínio dentro da mesma floresta. Fazendo isso criarei uma árvore de domínio. Entre domínios da mesma árvore, geralmente existe uma relação de confiança. Caso eu compre uma segunda empresa que já possua uma floresta, é possível criar uma relação de confiança entre florestas de modo que as duas se enxerguem, também conhecido como TRUST entre florestas.
> Dentro de um domínio (AD), eu posso ter N unidades organizacionais (OU), e cada uma delas segue um nível hierarquico. Essa OU é uma pequena porção administrativa do meu AD. 






---

## 1. O problema que o AD DS resolve

Antes de decorar sigla, entenda a dor. Imagine 500 servidores e 3.000 pessoas:

- Cada máquina teria sua **própria** lista de usuários → 3.000 contas para criar 500 vezes.
- Cada senha seria trocada em cada máquina, uma por uma.
- Não haveria como dizer "esta pessoa pode entrar só neste servidor".
- Nenhum log centralizado de "quem entrou onde, quando".

O AD DS resolve isso centralizando **identidade + autenticação + autorização + política** em um banco de dados replicado entre servidores. Você cria a conta **uma vez** e ela vale para o domínio inteiro.

## 2. O que é o AD DS

**Active Directory Domain Services (AD DS)** é o serviço de diretório do Windows Server: um banco de dados hierárquico, replicado e consultável, que guarda **objetos** (usuários, grupos, computadores, impressoras, servidores) e suas **propriedades**, e que responde a perguntas de autenticação e de política.

Três palavras que a prova usa e você precisa dominar:

| Palavra | Significado prático |
|---------|---------------------|
| **Directory** (diretório) | banco de dados de objetos e atributos, organizado em árvore |
| **Service** (serviço) | roda como serviço do Windows (`NTDS`), responde a consultas de rede |
| **Domain Services** | a versão "com domínio" (existe também o AD LDS, sem domínio) |

> [!warning] Pegadinha de prova
> **AD DS ≠ Entra ID.** AD DS é o serviço de diretório **local**, com Kerberos/NTLM, OUs e GPOs. Entra ID é o serviço de identidade **em nuvem**, com SAML/OAuth/OpenID Connect e **sem** OUs ou GPOs. Ver AD DS e a comparação que você já fez em AZ-104.

## 3. Estrutura lógica (o que você desenha no papel)

```
Forest (floresta)                       ← limite de SEGURANÇA
└── Tree (árvore)  contoso.com          ← namespace contíguo
    ├── Domain  contoso.com             ← limite de REPLICAÇÃO
    │   ├── OU  TI
    │   │   ├── OU  Servidores
    │   │   └── OU  Usuários
    │   └── OU  Vendas
    └── Domain  emea.contoso.com        ← domínio filho (mesma árvore)
```

| Conceito | O que é | Detalhe que cai na prova |
|----------|---------|--------------------------|
| **Forest** | conjunto de um ou mais domínios que compartilham **schema**, **configuração** e **global catalog** | é o **limite de segurança** do AD DS. Tudo dentro dela confia entre si automaticamente |
| **Tree** | domínios com **namespace contíguo** (`contoso.com` → `emea.contoso.com`) | árvore ≠ floresta: floresta pode ter árvores com nomes diferentes (`fabrikam.com`) |
| **Domain** | unidade de **replicação** e de administração | é o limite onde as **políticas de senha** do domínio se aplicam |
| **OU** | contêiner para **delegar administração** e **aplicar GPO** | não é limite de segurança — é limite de organização/delegação |
| **Site** | representação **física** (sub-redes bem conectadas) | site é topologia de rede, **não** de domínio. Um domínio pode ter vários sites |

> [!warning] Pegadinha clássica
> - "Qual é o limite de segurança?" → **forest**
> - "Qual é o limite de replicação?" → **domain**
> - "Onde eu delego administração?" → **OU**
> - "Onde eu controlo replicação entre escritórios?" → **site / site link**

## 4. Estrutura física (o que existe de verdade)

| Componente | Função |
|-----------|--------|
| **Domain controller (DC)** | servidor com a role AD DS que hospeda uma cópia gravável do banco (`NTDS.dit`) e autentica |
| **Global catalog (GC)** | DC que guarda também uma **cópia parcial** de todos os objetos de todos os domínios da floresta |
| **RODC** | DC **somente leitura**, para filial sem segurança física. Não guarda senhas por padrão |
| **DNS** | o AD DS **depende** de DNS: os clientes encontram os DCs por registros **SRV** (`_ldap._tcp.dc._msdcs...`) |
| **SYSVOL** | pasta compartilhada que replica GPOs e scripts entre DCs |
| **Sites / subnets** | mapeiam faixas de IP para locais físicos, para o cliente escolher o DC mais próximo |

> [!example] Caminhos e comandos para decorar
> - Banco do AD: `C:\Windows\NTDS\ntds.dit`
> - SYSVOL: `C:\Windows\SYSVOL\sysvol`
> - Verificar saúde do DC: `dcdiag`
> - Verificar replicação: `repadmin /replsummary`
> - Consultar domínio: `Get-ADDomain`, `Get-ADForest`
> - Promover DC: `Install-ADDSForest` / `Install-ADDSDomainController`
> - Testar registro SRV: `nslookup -type=SRV _ldap._tcp.dc._msdcs.contoso.com`

## 5. Componentes internos

| Componente | Em uma frase |
|-----------|--------------|
| **Schema** | a "planta" dos objetos: quais classes existem e quais atributos cada uma pode ter. Único por floresta |
| **Configuration partition** | guarda a topologia: sites, site links, serviços. Replica para toda a floresta |
| **Domain partition** | guarda os objetos do domínio (usuários, grupos, computadores). Replica só dentro do domínio |
| **Global catalog** | índice parcial de toda a floresta, usado em logon (UPN), grupos universais e buscas amplas |
| **FSMO roles** | 5 funções de "dono único" para operações que não podem ser simultâneas. Ver FSMO |
| **LDAP** | protocolo de consulta ao diretório (porta 389 / 636 LDAPS) |
| **Kerberos** | protocolo de autenticação padrão do domínio (porta 88). NTLM é o legado |

> [!warning] As 3 partições
> `Schema`, `Configuration` e `Domain`. Se a questão falar em "replicar para toda a floresta", é **schema** ou **configuration**. Se falar em "só dentro do domínio", é **domain partition**.

## 6. AD DS × Entra ID (reaproveitando seu AZ-104)

| | AD DS | Microsoft Entra ID |
|---|---|---|
| Onde roda | servidor local (ou VM) | nuvem (SaaS) |
| Protocolo de auth | **Kerberos / NTLM** | **SAML / OAuth / OpenID Connect / WS-Federation** |
| Consulta | LDAP | API REST sobre HTTPS (Graph) |
| Organização | OU, sites, GPO | grupos e papéis (sem OU, sem GPO) |
| Estrutura | forest → tree → domain → OU | tenant (flat) |
| Autenticação de dispositivo | domínio ingress | Entra join / hybrid join |

→ Sua nota detalhada: `AZ-104/módulo 1 - identity solutions.md`

## 7. Opções de implantação

| Opção | O que é | Quando usar | O que você administra |
|-------|---------|-------------|----------------------|
| **On-premises (físico/VM)** | DC no seu datacenter | controle total, latência baixa, requisito legal | tudo |
| **Azure IaaS (DC em VM)** | DC rodando em VM no Azure, em uma VNet própria | estender o AD para a nuvem, app legado que exige Kerberos | o SO, o AD, o patch |
| **Microsoft Entra Domain Services** | AD DS **gerenciado** (PaaS): você consome o domínio, a Microsoft cuida dos DCs | lift-and-shift de app que precisa de LDAP/Kerberos sem manter DC | nada do DC — só os objetos |

> [!tip] Regra de decisão
> Precisa de **controle do DC** (schema, FSMO, GPO completo, trust)? → IaaS ou on-prem.
> Só precisa que o app **funcione** com LDAP/Kerberos? → Entra Domain Services.

---

## 8. Como isso cai na prova

1. Diferenciar **forest / domain / OU** pelo papel (segurança / replicação / delegação).
2. Saber que **DNS é pré-requisito** e que o cliente localiza o DC por **SRV**.
3. Saber o que o **global catalog** guarda (cópia parcial de todos os domínios).
4. Escolher entre **IaaS DC** e **Entra Domain Services** por cenário.
5. Saber que **RODC** não cacheia senha por padrão.

## 9. Dúvidas para levar à próxima aula

> [!question]
> - [ ] ...
> - [ ] ...

## Próximo passo

- [ ] Ler AD DS, Floresta e domínio, Unidade Organizacional (OU), Controlador de domínio
- [ ] Responder 01 - AD DS - Perguntas de cabeça
- [ ] Lab: instalar a role e promover o primeiro DC de uma floresta nova
- [ ] Depois: `Aula 02 - Manage AD DS domain controllers and FSMO roles`

---
Domínio: 01 - AD DS - MOC · Índice: 00 - AZ-800 - MOC
