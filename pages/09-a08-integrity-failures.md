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
