---
layout: statement
class: statement-amber
---

<div class="eyebrow">PARTE 1</div>

# Correção do CTF

Para cada desafio: onde estava a falha, como explorar e como corrigir.

<!--
TODO: preencha um slide por desafio usando o modelo abaixo. Para adicionar mais, duplique o bloco entre os separadores "---".
-->

---
layout: two-cols-header
---

<div class="eyebrow">DESAFIO 1 · [CATEGORIA OWASP, EX.: A01]</div>

# [Nome do desafio]

[Uma frase sobre o que o desafio simulava e onde estava a flag.]

::left::

### 🏴 Como explorar

```http
GET /api/[endpoint] HTTP/1.1
Host: ctf.local
# [requisição ou payload usado]
```

::right::

### ✅ Correção

```java
// [trecho corrigido]
```

<div class="tip col-span-2">

**Lição:** [o que levar para o dia a dia]

</div>

---
layout: two-cols-header
---

<div class="eyebrow">DESAFIO 2 · [CATEGORIA OWASP]</div>

# [Nome do desafio]

[Uma frase sobre o que o desafio simulava e onde estava a flag.]

::left::

### 🏴 Como explorar

```http
POST /api/[endpoint] HTTP/1.1
Host: ctf.local
# [requisição ou payload usado]
```

::right::

### ✅ Correção

```java
// [trecho corrigido]
```

<div class="tip col-span-2">

**Lição:** [o que levar para o dia a dia]

</div>

---

<div class="eyebrow">CTF · PLACAR</div>

# Quem capturou o quê

<div class="grid grid-cols-3 gap-8 mt-12">
  <div class="stat"><div class="num">[N]</div>flags capturadas no total</div>
  <div class="stat"><div class="num">[N]</div>desafio mais resolvido: [nome]</div>
  <div class="stat"><div class="num">[N]</div>desafio menos resolvido: [nome]</div>
</div>
