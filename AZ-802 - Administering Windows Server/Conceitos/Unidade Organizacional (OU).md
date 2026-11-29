---
tipo: conceito
dominio: AD DS
tags:
  - az802
  - dominio/ad-ds
  - tipo/conceito
status: estudando
---

# Unidade Organizacional (OU)

**Organizational Unit** — contêiner lógico dentro de um domínio.

## Definição

Objeto do AD DS usado para **organizar** objetos e, principalmente, para **delegar administração** e **aplicar GPO**.

## Para que serve (e para que NÃO serve)

| Serve | Não serve |
|-------|-----------|
| Delegar controle administrativo de um escopo | Isolar segurança (quem é admin de uma OU consegue atacar o domínio) |
| Aplicar GPO a um conjunto de objetos | Controlar replicação (isso é site) |
| Organizar por função, região ou projeto | Substituir grupo de segurança em permissão de arquivo (use grupo na ACL) |

## Estrutura típica

```
contoso.com
├── OU Corp
│   ├── OU Users        (contas de pessoas)
│   ├── OU Computers    (workstations)
│   ├── OU Servers
│   └── OU Groups
├── OU Filiais
│   ├── OU SP
│   └── OU RJ
└── OU Service Accounts
```

## Detalhes que caem na prova

- **OU ≠ grupo.** OU é contêiner de organização/política; grupo é principal de segurança para permissão.
- **OU ≠ site.** Site é topologia física de rede.
- Uma GPO vinculada à OU aplica a todos os objetos dela, incluindo sub-OUs (**herança**).
- **Bloquear herança** e **Enforced** são mecanismos de conflito → ver [[GPO]].
- `Protected Users`, `Domain Controllers` e `Computers` são contêineres/OU **padrão** — não mova o que não entende.

## Comandos

```powershell
New-ADOrganizationalUnit -Name "Servidores" -Path "OU=Corp,DC=contoso,DC=com"
Get-ADOrganizationalUnit -Filter * | Select Name, DistinguishedName
```

## Onde apareceu

- [[Aula 01 - Introduction to AD DS]]
