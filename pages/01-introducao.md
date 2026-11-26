<div class="eyebrow">AGENDA</div>

# O que vamos ver hoje

<div class="grid grid-cols-3 gap-3 mt-6 text-sm">
  <div class="step"><span class="n">01</span><b>Pilares da segurança</b><br>O que exatamente estamos protegendo</div>
  <div class="step"><span class="n">02</span><b>OWASP Top 10:2025</b><br>Os 10 riscos, um por um, com Java e Spring</div>
  <div class="step"><span class="n">03</span><b>Exemplos práticos</b><br>Código vulnerável lado a lado com a correção</div>
  <div class="step"><span class="n">04</span><b>Boas práticas no dia a dia</b><br>O que levar para o code review</div>
  <div class="step"><span class="n">05</span><b>Shift Security Left</b><br>Segurança desde o design, não só no fim</div>
  <div class="step"><span class="n">06</span><b>Mini CTF</b><br>Hora de colocar a mão na massa</div>
  <div class="step"><span class="n">07</span><b>Correção do CTF</b><br>A falha, a exploração e a correção de cada desafio</div>
  <div class="step"><span class="n">08</span><b>OWASP API Security Top 10</b><br>Os riscos específicos de APIs</div>
  <div class="step"><span class="n">09</span><b>OWASP Top 10 para LLM</b><br>Segurança em apps que usam IA generativa</div>
</div>

---

<div class="eyebrow">ANTES DO TOP 10</div>

# Pilares da segurança da informação

<div class="pillars mt-8">
  <div v-click class="pgroup">
    <div class="ph">O QUE PROTEGER</div>
    <div class="pl"><b>Confidencialidade</b>Só quem pode, vê</div>
    <div class="pl"><b>Integridade</b>Ninguém altera sem permissão</div>
    <div class="pl"><b>Disponibilidade</b>Funciona quando precisa</div>
  </div>
  <div v-click class="pgroup">
    <div class="ph">COMO AGIR</div>
    <div class="pl"><b>Prevenção</b>Impedir que aconteça</div>
    <div class="pl"><b>Detecção</b>Perceber quando acontece</div>
    <div class="pl"><b>Resposta</b>Conter e corrigir</div>
  </div>
  <div v-click class="pgroup">
    <div class="ph">COM O QUÊ</div>
    <div class="pl"><b>Tecnologia</b>Ferramentas e código</div>
    <div class="pl"><b>Processos</b>Revisão, pipeline, resposta a incidente</div>
    <div class="pl"><b>Pessoas</b>Conscientização e treinamento do time</div>
  </div>
</div>

<!--
Confidencialidade, Integridade e Disponibilidade (CID, ou CIA em inglês) são a base. Cada risco do Top 10 ataca pelo menos um desses três. Vale voltar a esse slide em cada categoria: "qual pilar quebrou aqui?".
-->

---

<div class="eyebrow">OPEN WORLDWIDE APPLICATION SECURITY PROJECT</div>

# O que é a OWASP

<img src="/img/owasp-logo.webp" alt="Logo da OWASP" class="abs-tr mt-8 mr-12 w-20" />

Fundação sem fins lucrativos que trabalha para melhorar a segurança do software. Tudo é aberto, feito pela comunidade, e qualquer pessoa pode contribuir.

<div class="grid grid-cols-3 gap-4 mt-8 text-sm">
  <div class="item"><span class="code">Top 10</span> Os riscos mais comuns em apps web</div>
  <div class="item"><span class="code">ASVS</span> Requisitos para verificar a segurança de uma aplicação</div>
  <div class="item"><span class="code">WSTG</span> Guia de testes de segurança web</div>
  <div class="item"><span class="code">Cheat Sheets</span> Receitas curtas de como fazer certo</div>
  <div class="item"><span class="code">Dependency-Check</span> Procura CVEs nas suas dependências</div>
  <div class="item"><span class="code">Juice Shop</span> Loja vulnerável para treinar ataques</div>
</div>

<div class="tip">Além dos projetos, há artigos, metodologias, eventos e capítulos locais em várias cidades.</div>

<!--
O ZAP, scanner de segurança web, nasceu como projeto OWASP e hoje é mantido fora da fundação, mas continua gratuito.
-->

---
layout: default
---

<div class="eyebrow">O QUE É O OWASP TOP 10</div>

# Uma lista guiada por dados reais

Um documento de conscientização para priorizar riscos — não um checklist de compliance. Atualizado a cada 3–4 anos com dados de empresas e consulta a especialistas; a edição 2025 é a primeira desde 2021. **É um baseline:** cobre os riscos mais recorrentes, não todos os possíveis.

<div class="grid grid-cols-3 gap-8 mt-12">
  <div v-click class="stat"><div class="num">2,8 mi</div>aplicações na base de dados</div>
  <div v-click class="stat"><div class="num">589</div>CWEs analisadas (eram ~400 em 2021)</div>
  <div v-click class="stat"><div class="num">248</div>CWEs agrupadas nas 10 categorias</div>
</div>

<!--
O Top 10 é sobre riscos, não uma lista exaustiva de vulnerabilidades. Cada categoria agrupa várias CWEs.
-->

---

<div class="eyebrow">2021 → 2025</div>

# O que mudou na lista

<div class="groups">
  <div v-click class="grp hot">
    <div class="gh">NOVAS</div>
    <div class="mc"><div class="k">A03 · ex-A06</div>Software Supply Chain Failures</div>
    <div class="mc"><div class="k">A10 · nova</div>Mishandling of Exceptional Conditions</div>
  </div>
  <div v-click class="grp">
    <div class="gh">SUBIU OU FUNDIU</div>
    <div class="mc"><div class="k">A02 · era #5</div>Security Misconfiguration</div>
    <div class="mc"><div class="k">SSRF · era #10</div>Agora faz parte da A01</div>
  </div>
  <div v-click class="grp">
    <div class="gh">DESCERAM</div>
    <div class="mc"><div class="k">A04 · era #2</div>Cryptographic Failures</div>
    <div class="mc"><div class="k">A05 · era #3</div>Injection</div>
    <div class="mc"><div class="k">A06 · era #4</div>Insecure Design</div>
  </div>
  <div v-click class="grp">
    <div class="gh">MESMA POSIÇÃO</div>
    <div class="mc"><div class="k">A01 · + SSRF</div>Broken Access Control</div>
    <div class="mc"><div class="k">A07 · renomeada</div>Authentication Failures</div>
    <div class="mc"><div class="k">A08</div>Software or Data Integrity Failures</div>
    <div class="mc"><div class="k">A09 · renomeada</div>Security Logging &amp; Alerting Failures</div>
  </div>
</div>

<!--
Leia da esquerda para a direita: duas novas; configuração subiu de #5 para #2 e SSRF foi absorvido pela A01; criptografia, injeção e design inseguro desceram duas posições; as demais ficaram no lugar, duas com nome novo.
-->


---

<div class="eyebrow">EVOLUÇÃO DA LISTA</div>

# 2017 → 2021 → 2025

<div class="flex flex-col gap-3 mt-4">
  <div><img src="/img/top10-2017-2021.webp" alt="Mapa das categorias de 2017 para 2021" class="fig h-40" /><div class="cap">Versões anteriores: 2017 → 2021</div></div>
  <div><img src="/img/top10-2021-2025.webp" alt="Mapa das categorias de 2021 para 2025" class="fig h-40" /><div class="cap">Versão atual: 2021 → 2025</div></div>
</div>

<!--
A cada edição, categorias se fundem, mudam de nome e trocam de posição. Exemplo: XSS era uma categoria própria em 2017 e foi absorvido por Injection em 2021.
-->

---

<div class="eyebrow">VISÃO GERAL</div>

# As 10 categorias de 2025

<div class="grid grid-cols-2 gap-x-8 gap-y-3 mt-8">
  <div class="item"><span class="code">A01</span> Broken Access Control</div>
  <div class="item"><span class="code">A06</span> Insecure Design</div>
  <div class="item"><span class="code">A02</span> Security Misconfiguration</div>
  <div class="item"><span class="code">A07</span> Authentication Failures</div>
  <div class="item"><span class="code">A03</span> Software Supply Chain Failures <span class="tag">NOVA</span></div>
  <div class="item"><span class="code">A08</span> Software or Data Integrity Failures</div>
  <div class="item"><span class="code">A04</span> Cryptographic Failures</div>
  <div class="item"><span class="code">A09</span> Security Logging &amp; Alerting Failures</div>
  <div class="item"><span class="code">A05</span> Injection</div>
  <div class="item"><span class="code">A10</span> Mishandling of Exceptional Conditions <span class="tag">NOVA</span></div>
</div>

---

<div class="eyebrow">ANTES DE COMEÇAR</div>

# Termos que vão aparecer

<div class="grid grid-cols-2 gap-x-8 gap-y-3 mt-8 text-base">
  <div class="item"><span class="code">CVE</span> Falha específica num produto específico</div>
  <div class="item"><span class="code">CWE</span> Tipo de fraqueza, como “SQL injection”</div>
  <div class="item"><span class="code">IDOR</span> Acessar dados de outro usuário trocando um ID</div>
  <div class="item"><span class="code">SSRF</span> Fazer o servidor chamar uma URL do atacante</div>
  <div class="item"><span class="code">XSS</span> Injetar JavaScript no navegador de outra pessoa</div>
  <div class="item"><span class="code">SBOM</span> Lista de todas as dependências do software</div>
  <div class="item"><span class="code">Hash</span> Resumo irreversível; usado para guardar senhas</div>
  <div class="item"><span class="code">MFA</span> Login com mais de um fator</div>
</div>
