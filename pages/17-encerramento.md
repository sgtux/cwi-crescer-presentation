<div class="eyebrow">LEVE PARA O CODE REVIEW</div>

# Checklist de APIs e IA

<div class="grid grid-cols-3 gap-4 mt-6 text-sm">
  <div v-click class="step"><b>API1 · Dono em todo ID</b><br>Todo endpoint que recebe um ID filtra pelo usuário logado.</div>
  <div v-click class="step"><b>API3 · DTO, nunca entidade</b><br>Entrada e saída com campos explícitos.</div>
  <div v-click class="step"><b>API4 · API6 · Limites</b><br>Paginação máxima, rate limit e proteção dos fluxos críticos.</div>
  <div v-click class="step"><b>LLM01 · LLM03 · Agente com freio</b><br>Ferramentas específicas, permissões do usuário e confirmação humana.</div>
  <div v-click class="step"><b>LLM08 · Prompt sem segredo</b><br>Parta do princípio de que o prompt de sistema vai vazar.</div>
  <div v-click class="step"><b>LLM10 · Saída é input</b><br>Valide, parametrize e escape o que o modelo gerar.</div>
</div>

---
layout: end
---

# Obrigado!

Referências: [owasp.org/Top10/2025](https://owasp.org/Top10/2025/) · [api-security.owasp.org](https://api-security.owasp.org/) · [genai.owasp.org](https://genai.owasp.org/)

<div class="text-sm opacity-60 font-mono mt-8">Gabriel Rosa · [e-mail ou LinkedIn]</div>
