---
layout: two-cols-header
---

<div class="eyebrow">A04 · FALHAS CRIPTOGRÁFICAS · DESCEU DE #2 PARA #4</div>

# Cryptographic Failures

Dados sensíveis protegidos com algoritmo fraco — ou sem proteção nenhuma.

::left::

### ❌ Vulnerável

```java
MessageDigest md =
    MessageDigest.getInstance("MD5");
byte[] hash =
    md.digest(senha.getBytes());
// MD5 é rápido e sem salt
```

::right::

### ✅ Seguro

```java
PasswordEncoder enc =
    new BCryptPasswordEncoder();
String hash = enc.encode(senha);
// salt automático, lento de propósito
boolean ok = enc.matches(digitada, hash);
```

<div class="tip col-span-2">

**Na prática:** para tokens use `SecureRandom` (nunca `Random` ou `Math.random`), HTTPS sempre, e nenhuma chave secreta no código ou no Git.

</div>

<!--
Explique por que “lento” é bom: quem vaza o banco precisa testar bilhões de senhas. Hash não é criptografia: não dá para “descriptografar”, só comparar.
-->
