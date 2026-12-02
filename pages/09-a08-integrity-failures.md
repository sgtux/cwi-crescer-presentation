---
layout: statement
class: risk-intro
---

<div class="ri-code">A08</div>

# Falhas de Integridade

<div class="ri-en">Software or Data Integrity Failures</div>

<div class="ri-move ri-same">= Continua em #8</div>

---

<div class="eyebrow">A08 · FALHAS DE INTEGRIDADE · CONTINUA #8</div>

# Confiar sem verificar

Usar software, atualizações ou dados sem validar a **integridade** (não foi alterado no caminho) e a **autenticidade** (veio mesmo de quem diz).

<div class="grid grid-cols-2 gap-8 mt-6">
<div>

### Downloads e artefatos

O fornecedor publica o hash do arquivo. Compare antes de usar:

```bash
$ sha256sum OpenJDK21U-jdk_x64_linux.tar.gz
5f3a…  OpenJDK21U-jdk_x64_linux.tar.gz
# tem que bater com o hash do site oficial
```

</div>
<div>

### Dados: serialização

Serializar é transformar um objeto em bytes ou texto para guardar ou enviar, e depois reconstruí-lo.

**Desserialização insegura:** reconstruir objetos a partir de dados não confiáveis sem validar. Em Java, isso pode executar código.

</div>
</div>


---

<div class="eyebrow">A08 · EM DIAGRAMAS</div>

# Integridade e serialização

<div class="grid grid-cols-2 gap-8 mt-6 items-start">
<div>
  <img src="/img/a08-integridade.webp" alt="Atacante no meio altera o download entre a vítima e o site" class="fig h-56" />
  <div class="cap">Sem verificar integridade, quem está no meio troca o arquivo ou a atualização no caminho.</div>
</div>
<div>
  <img src="/img/a08-serializacao.webp" alt="Objeto vira bytes, vai para arquivo, banco ou memória, e volta a ser objeto" class="fig h-56" />
  <div class="cap">Serialização: objeto → bytes (arquivo, banco, memória) → objeto. O perigo está na volta.</div>
</div>
</div>

---
layout: two-cols-header
---

<div class="eyebrow">A08 · JWT E O ALGORITMO "NONE"</div>

# Um token que não verifica a própria assinatura

O header de um JWT diz qual algoritmo usar. Se o atacante manda `"alg": "none"` e sem assinatura, bibliotecas mal usadas aceitam o token como válido.

::left::

### ❌ Vulnerável

```java
// só decodifica: NÃO confere assinatura
DecodedJWT jwt = JWT.decode(token);
String papel = jwt.getClaim("papel")
    .asString();
// {"alg":"none"} + {"papel":"ADMIN"}
```

::right::

### ✅ Seguro

```java
// algoritmo e chave fixados no servidor
DecodedJWT jwt = JWT
    .require(Algorithm.HMAC256(segredo))
    .withIssuer("crescer-api")
    .build()
    .verify(token); // lança se inválido
```

<div class="tip col-span-2">

**Na prática:** o servidor define o algoritmo, nunca o token. Com Spring Security, prefira `oauth2ResourceServer(o -> o.jwt(withDefaults()))`, que já valida assinatura, expiração e emissor.

</div>


---

<div class="eyebrow">A08 · THE NONE ALGORITHM</div>

# O mesmo token, sem assinatura

<div class="grid grid-cols-2 gap-8 mt-6 items-start">
<div>
  <img src="/img/a08-jwt-none-2.webp" alt="JWT original com alg HS256" class="fig h-48" />
  <div class="cap"><b>Original:</b> <code>"alg": "HS256"</code>, com assinatura.</div>
</div>
<div>
  <img src="/img/a08-jwt-none-1.webp" alt="JWT adulterado com alg none" class="fig h-48" />
  <div class="cap"><b>Adulterado:</b> header trocado para <code>"alg": "none"</code> e assinatura removida (o token termina no ponto). Agora o payload pode ser alterado à vontade.</div>
</div>
</div>

---
layout: two-cols-header
---

<div class="eyebrow">A08 · FALHAS DE INTEGRIDADE · CONTINUA #8</div>

# Software or Data Integrity Failures

O sistema confia em código ou dados sem verificar se foram alterados.

::left::

### ❌ Vulnerável

```java
ObjectInputStream in =
    new ObjectInputStream(
        req.getInputStream());
Pedido p = (Pedido) in.readObject();
// objeto malicioso pode executar código
```

::right::

### ✅ Seguro

```java
// receba JSON num DTO simples
PedidoDto p = mapper.readValue(
    req.getInputStream(),
    PedidoDto.class);
// nunca ative o default typing do Jackson
```

<div class="tip col-span-2">

**Na prática:** não use serialização nativa do Java com dados de fora, use SRI em scripts de CDN e baixe artefatos só de repositórios confiáveis.

</div>
