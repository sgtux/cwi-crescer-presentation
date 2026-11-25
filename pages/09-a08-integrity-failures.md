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
