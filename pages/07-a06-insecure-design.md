---
layout: statement
class: risk-intro
---

<div class="ri-code">A06</div>

# Design Inseguro

<div class="ri-en">Insecure Design</div>

<div class="ri-move ri-down">↓ Desceu de #4 para #6</div>

---

<div class="eyebrow">A06 · DESIGN INSEGURO · DESCEU DE #4 PARA #6</div>

# Security by Design

Desenhar o software pensando, desde o início, em como mitigar os riscos que ele pode ter. Apoia-se em modelagem de ameaças, Shift Left e arquiteturas de referência.

<div class="grid grid-cols-3 gap-3 mt-8 text-sm">
  <div v-click class="item"><span class="code">1</span> Padrões de projeto estabelecidos</div>
  <div v-click class="item"><span class="code">2</span> Menor privilégio e negar por padrão</div>
  <div v-click class="item"><span class="code">3</span> Defesa em profundidade (várias camadas)</div>
  <div v-click class="item"><span class="code">4</span> Confiança zero (Zero Trust)</div>
  <div v-click class="item"><span class="code">5</span> Nada de segurança por obscuridade</div>
  <div v-click class="item"><span class="code">6</span> Manter a segurança simples</div>
</div>

---

<div class="eyebrow">A06 · DESIGN ≠ IMPLEMENTAÇÃO</div>

# Uma implementação perfeita não salva um design inseguro

<div class="grid grid-cols-2 gap-8 mt-8">
<div class="step">

**Exemplo: "pergunta secreta" para recuperar senha**

*"Qual o nome do seu primeiro animal de estimação?"*

O código pode estar impecável: query parametrizada, hash da resposta, rate limit… e mesmo assim qualquer pessoa que conheça a vítima (ou veja o Instagram dela) responde.

</div>
<div>

- **OWASP ASVS:** a aplicação não deve usar dicas de senha nem "perguntas secretas".
- Uma resposta que mais de uma pessoa sabe **não prova identidade**.
- O problema está no **requisito**, então a correção é mudar o fluxo: link por e-mail com expiração, MFA.

</div>
</div>

---

<div class="eyebrow">A06 · SHIFT SECURITY LEFT</div>

# Segurança em todas as etapas, não só no fim

<div class="pipeline mt-8">
  <div class="stage"><b>Plan</b><span>Modelagem de ameaças, requisitos de segurança</span></div>
  <div class="stage"><b>Code</b><span>Pre-commit, scan de segredos, code review</span></div>
  <div class="stage"><b>Build</b><span>SAST e SCA (Dependency-Check)</span></div>
  <div class="stage"><b>Test</b><span>DAST (ZAP), testes de stress</span></div>
  <div class="stage"><b>Deploy</b><span>Scan de imagem e de configuração</span></div>
  <div class="stage"><b>Operate · Monitor</b><span>Logs, alertas, resposta a incidente</span></div>
</div>

<div class="tip mt-8">

**Shift Left** = trazer a segurança para a esquerda do pipeline, perto de quem escreve o código. Quanto mais cedo um problema aparece, mais barato é corrigir. **DevSecOps** é colocar isso no ciclo de CI/CD como rotina, não como um portão no fim.

</div>


---

<div class="eyebrow">A06 · SHIFT LEFT E DEVSECOPS</div>

# Segurança dentro do pipeline

<div class="grid grid-cols-2 gap-8 mt-6 items-start">
<div>
  <img src="/img/a06-cicd.webp" alt="Pipeline CI/CD com verificações de segurança em cada etapa" class="fig h-64" />
  <div class="cap">Cada etapa do CI/CD ganha uma checagem: pre-commit, SAST, SCA, DAST, monitoramento.</div>
</div>
<div>
  <img src="/img/a06-devsecops.webp" alt="Ciclo DevSecOps com plan, build, test, deploy, operate e monitor" class="fig h-64" />
  <div class="cap">DevSecOps: segurança no ciclo inteiro, do planejamento ao monitoramento.</div>
</div>
</div>

---

<div class="eyebrow">A06 · MODELAGEM DE AMEAÇAS</div>

# Threat modeling em 4 perguntas

<div class="grid grid-cols-2 gap-8 mt-4">
<div>
<div class="flex flex-col gap-3 mt-4">
  <div class="item"><span class="code">1</span> Em que estamos trabalhando?</div>
  <div class="item"><span class="code">2</span> O que pode dar errado?</div>
  <div class="item"><span class="code">3</span> O que vamos fazer sobre isso?</div>
  <div class="item"><span class="code">4</span> Fizemos um bom trabalho?</div>
</div>
<div class="tip">Uma ameaça pede ação quando <b>probabilidade</b> e <b>impacto</b> são consideráveis.</div>
</div>
<div class="text-sm">

**STRIDE** (Microsoft) ajuda a responder a pergunta 2:

| Ameaça | O atacante… | Quebra |
|---|---|---|
| **S**poofing | finge ser outra pessoa | Autenticação |
| **T**ampering | altera dados em trânsito | Integridade |
| **R**epudiation | age sem deixar rastro | Não repúdio |
| **I**nfo disclosure | lê dados privados | Confidencialidade |
| **D**enial of service | derruba o serviço | Disponibilidade |
| **E**levation of privilege | ganha permissão extra | Autorização |

</div>
</div>

<!--
Faça um exercício rápido com o público: pegue a funcionalidade de cupom do próximo slide e passe pelas 6 letras do STRIDE.
-->

---
layout: two-cols-header
---

<div class="eyebrow">A06 · DESIGN INSEGURO · DESCEU DE #4 PARA #6</div>

# Insecure Design

O código faz exatamente o que foi pedido — o problema é o que foi pedido.

::left::

### ❌ Vulnerável

```java
void aplicarCupom(Pedido p, String cod) {
  Cupom c = cupons.buscar(cod);
  p.desconto(c.getValor());
}
// o mesmo cupom funciona infinitas vezes
```

::right::

### ✅ Seguro

```java {3-5,7}
void aplicarCupom(Pedido p, String cod) {
  Cupom c = cupons.buscar(cod);
  if (c.expirado()
      || c.jaUsadoPor(p.cliente()))
    throw new CupomInvalidoException();
  p.desconto(c.getValor());
  c.registrarUso(p.cliente());
}
```

<div class="tip col-span-2">

**Na prática:** antes de codar, pergunte “como alguém poderia abusar disso?” e transforme as respostas em critérios de aceite e testes.

</div>
