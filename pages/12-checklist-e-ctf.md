---
layout: statement
class: statement-amber
---

<div class="eyebrow">A LIÇÃO PARA QUEM ESTÁ COMEÇANDO</div>

# Segurança começa no seu próximo commit.

Quase todos esses riscos nascem em decisões do dia a dia: uma query, uma dependência, um catch vazio, uma propriedade esquecida.

---

<div class="eyebrow">LEVE PARA O CODE REVIEW</div>

# Checklist do dev Java

<div class="grid grid-cols-3 gap-4 mt-6 text-sm">
  <div v-click class="step"><b>A01 · Filtre pelo dono</b><br>Toda busca por ID checa se o recurso é do usuário logado.</div>
  <div v-click class="step"><b>A02 · Nada de segredo no Git</b><br>Senhas e chaves vêm do ambiente ou de um cofre.</div>
  <div v-click class="step"><b>A03 · Dependências em dia</b><br>Rode o dependency-check e não ignore os alertas do bot.</div>
  <div v-click class="step"><b>A04 · A07 · BCrypt e Spring Security</b><br>Nunca MD5 para senha, nunca login feito do zero.</div>
  <div v-click class="step"><b>A05 · Sempre parâmetro</b><br>PreparedStatement ou :param no JPA. Concatenar SQL, jamais.</div>
  <div v-click class="step"><b>A09 · A10 · Trate e registre erros</b><br>Sem catch vazio, falha fechada e log sem dados sensíveis.</div>
</div>

---
layout: center
---

# Perguntas?

Referência completa: [owasp.org/Top10/2025](https://owasp.org/Top10/2025/)

<div class="text-sm opacity-60 font-mono mt-8">Gabriel Rosa · [e-mail ou LinkedIn]</div>

---
layout: statement
class: statement-amber
---

<div class="eyebrow">MÃO NA MASSA</div>

# Mini CTF

Encontre e explore as falhas que vimos hoje. Cada flag capturada é uma vulnerabilidade a menos em produção.

<div class="next-day">
  <div class="nd-h">DEPOIS DO CTF</div>
  <div class="nd-items">
    <span>Correção do CTF</span>
    <span>Cabeçalhos, criptografia e sessões</span>
    <span>OWASP API Security Top 10</span>
    <span>OWASP Top 10 para LLM</span>
  </div>
</div>

<!--
Fica na tela durante o CTF. Passe aqui o link do ambiente, as regras e o tempo disponível.
-->
