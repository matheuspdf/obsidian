---
tipo: conceito
dominio: AD DS
tags:
  - az802
  - dominio/ad-ds
  - tipo/conceito
status: estudando
---

# Floresta e domínio

## Forest (floresta)

Conjunto de um ou mais domínios que **compartilham**:
- o mesmo **schema**
- a mesma **configuration partition**
- o mesmo **global catalog**
- relações de confiança **automáticas e bidirecionais** entre todos os domínios

> [!important] É o **limite de segurança** do AD DS.
> Um administrador de qualquer domínio da floresta é, na prática, confiável pelos demais. Por isso "floresta" é a resposta sempre que a pergunta envolver isolamento de segurança.

## Tree (árvore)

Domínios que compartilham um **namespace contíguo**: `contoso.com` → `emea.contoso.com` → `asia.emea.contoso.com`.
Uma floresta pode conter **várias árvores** (nomes diferentes, ex.: `contoso.com` e `fabrikam.com`).

## Domain (domínio)

- **Limite de replicação**: a partição de domínio replica somente entre os DCs daquele domínio.
- **Limite administrativo**: as políticas de senha padrão valem para o domínio inteiro.
- Pode ter domínios **filhos** (child domain) com nome derivado do pai.

## Comparativo rápido

| Pergunta da prova | Resposta |
|---|---|
| Limite de segurança | **forest** |
| Limite de replicação | **domain** |
| Limite de delegação administrativa | **OU** |
| Namespace contíguo | **tree** |
| Compartilha schema + GC | **forest** |

## Regras práticas

- Quer **isolar segurança** entre duas empresas? Duas **florestas** + trust.
- Quer apenas **separar administração** por filial? **OU** dentro do mesmo domínio.
- Quer **controlar replicação** por região? **Sites** dentro do mesmo domínio.
- Adicionar domínio filho **aumenta** custo de administração. Na maioria dos casos modernos: **um domínio, muitas OUs**.

## Onde apareceu

- [[Aula 01 - Introduction to AD DS]]
