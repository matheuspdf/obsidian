---
tipo: guia
tags:
  - az802
  - tipo/guia
---

# Como este caderno funciona

Regras curtas, feitas pra você não perder tempo decidindo onde salvar as coisas.

## 1. Nomes de arquivo

| Tipo | Padrão | Exemplo |
|------|--------|---------|
| Aula | `Aula NN - Título da plataforma` | `Aula 01 - Introduction to AD DS` |
| Conceito | O termo, como aparece na prova | `Controlador de domínio` / `FSMO` |
| Lab | `Lab NN - Tema` | `Lab 01 - Promover DC no Server Core` |
| MOC | `NN - Tema - MOC` | `04 - Networking - MOC` |

> [!important] Regra de ouro
> **Nunca** numere conceito (`03 - DNS`). Se o termo muda de módulo, o número mente. Numeração só em aulas e MOCs.

## 2. Uma aula = uma nota. Um conceito = uma nota.

- **Nota de aula** = o registro cronológico do que você viu. Fica grande, tem print, tem dúvida solta.
- **Nota de conceito** = a definição definitiva, atemporal. Curta, com tabela comparativa e pegadinha de prova.

Elas se ligam: a aula linka `[[FSMO]]`, e a nota de conceito linka de volta a(s) aula(s) onde apareceu. Assim, quando você revisar FSMO em 3 meses, cai direto no ponto.

## 3. Tags fixas (use só estas)

```
#az802                       → tudo do curso
#dominio/ad-ds               → #dominio/hibrido #dominio/vms #dominio/rede
                               #dominio/storage #dominio/seguranca #dominio/monitor
#tipo/aula #tipo/conceito #tipo/lab #tipo/revisao #tipo/moc #tipo/guia
#duvida                      → o que você ainda não entendeu
```

Máximo de tags por nota: **4**. Tag demais = tag inútil.

O andamento fica na propriedade `status` do frontmatter (não em tag):

`nao-iniciado` → `estudando` → `revisar` → `dominado`

## 4. Convenções dentro da nota

| Bloco | Uso |
|-------|-----|
| `> [!info] Objetivos` | o que a aula promete entregar (copiado do MS Learn) |
| `> [!pencil] Minhas anotações` | seu texto cru, ainda não organizado |
| `> [!warning] Pegadinha de prova` | o que a Microsoft adora cobrar (diferença sutil) |
| `> [!example] Comando / caminho` | PowerShell, caminho de console, nome de política |
| `> [!question] Dúvida` | o que ficou em aberto |
| `> [!success]- Resposta` | resposta escondida, pra revisão ativa (o `-` deixa recolhido) |

## 5. Imagens

Hoje todos os prints caem na raiz do vault (`Pasted image ....png`). Recomendo mudar:

**Configurações → Arquivos e links → Pasta de anexos padrão** → `anexos`

Os links `![[Pasted image ...]]` continuam funcionando (o Obsidian busca por nome), então nada quebra. Se quiser, eu ajusto o `.obsidian/app.json` pra você.

## 6. Git

Você tem o plugin **obsidian-git** ativo. Um commit por sessão de estudo, mensagem tipo `az802: aula 02 - FSMO`. Isso te dá histórico do próprio aprendizado — e é ótimo pra ver evolução em 6 meses.

## 7. O que eu faço quando você me manda o dump da aula

1. Separo **fato oficial** (MS Learn) de **observação sua**.
2. Corrijo imprecisão — sem apagar sua frase, marcando com ~~riscado~~ + nota.
3. Extraio conceitos para `Conceitos/`.
4. Crio/atualizo a tabela comparativa e as pegadinhas.
5. Gero 5–10 perguntas de revisão ativa.
6. Marco o que precisa de lab.

---
Índice: [[00 - AZ-802 - MOC]]
