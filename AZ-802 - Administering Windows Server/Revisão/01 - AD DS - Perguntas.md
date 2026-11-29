---
tipo: revisao
dominio: AD DS
tags:
  - az802
  - dominio/ad-ds
  - tipo/revisao
status: revisar
---

# 01 · AD DS — Perguntas de revisão

> [!tip] Como usar (leva 10 min)
> 1. Responda **de cabeça** ou em voz alta.
> 2. Só depois clique para abrir a resposta.
> 3. Errou? Marque a pergunta com `#errei` e volte em 2 dias — não no mesmo dia.

---

### Bloco 1 — Estrutura

**1. Qual é o limite de segurança do AD DS?**
> [!success]- Resposta
> A **floresta** (forest). Todos os domínios de uma floresta confiam entre si automaticamente.

**2. Qual é o limite de replicação?**
> [!success]- Resposta
> O **domínio**. A partição de domínio replica somente entre os DCs daquele domínio.

**3. Para que serve uma OU?**
> [!success]- Resposta
> Organizar objetos, **delegar administração** e **aplicar GPO**. Não é limite de segurança.

**4. Um domínio pode ter vários sites? Um site pode ter vários domínios?**
> [!success]- Resposta
> Sim para os dois. Site representa topologia **física** (sub-redes bem conectadas), não lógica.

**5. Qual a diferença entre tree e forest?**
> [!success]- Resposta
> **Tree** = domínios com namespace **contíguo**. **Forest** = uma ou mais trees que compartilham schema, configuration e global catalog.

---

### Bloco 2 — Componentes

**6. O que o global catalog guarda de diferente de um DC comum?**
> [!success]- Resposta
> Uma **cópia parcial (read-only) de todos os objetos de todos os domínios da floresta**. Serve para logon com UPN, grupos universais e buscas amplas.

**7. Quais são as 3 partições do AD DS e o que cada uma replica?**
> [!success]- Resposta
> **Schema** (toda a floresta), **Configuration** (toda a floresta) e **Domain** (só o domínio).

**8. Por que o AD DS depende de DNS?**
> [!success]- Resposta
> Porque o cliente localiza o DC pelos registros **SRV** (`_ldap._tcp.dc._msdcs.<dominio>`), e o domínio usa zonas integradas ao AD.

**9. Quais portas você precisa liberar entre cliente e DC?**
> [!success]- Resposta
> 53 (DNS), 88 (Kerberos), 389 (LDAP) / 636 (LDAPS), 445 (SMB/SYSVOL), 3268/3269 (global catalog), 123 (NTP).

**10. Um RODC guarda hash de senha dos usuários?**
> [!success]- Resposta
> **Não por padrão.** Só guarda se a conta estiver autorizada na *Password Replication Policy*, e a replicação é unidirecional.

---

### Bloco 3 — Implantação e decisão

**11. Empresa quer AD DS com controle total de schema e GPO, mas sem datacenter próprio. O que indicar?**
> [!success]- Resposta
> **DC em Azure IaaS (VM)** — você administra o DC. (Entra Domain Services não dá controle do DC.)

**12. Aplicação legada precisa de LDAP e Kerberos, e a empresa não quer administrar DC. O que indicar?**
> [!success]- Resposta
> **Microsoft Entra Domain Services** (AD DS gerenciado, PaaS).

**13. O que acontece se você restaurar um DC a partir de um snapshot de VM antigo?**
> [!success]- Resposta
> Risco de **USN rollback**: o DC "volta no tempo" e a replicação quebra. Em DC virtualizado, use restore ciente do AD ou marcadores de VM-Generation ID.

**14. Qual role FSMO é a referência de tempo do domínio?**
> [!success]- Resposta
> **PDC Emulator**.

---

## Autoavaliação

| Bloco | Acertos | Revisar em |
|-------|:-------:|-----------|
| Estrutura | /5 | |
| Componentes | /5 | |
| Implantação | /4 | |

> [!warning] Se acertou menos de 70%
> Não avance para a aula 02. Releia [[Aula 01 - Introduction to AD DS]] e refaça em 24h.

---
Domínio: [[01 - AD DS - MOC]]
