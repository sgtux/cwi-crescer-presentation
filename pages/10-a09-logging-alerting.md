---
layout: two-cols-header
---

<div class="eyebrow">A09 · FALHAS DE LOG E ALERTA · CONTINUA #9</div>

# Security Logging & Alerting Failures

Se nada é registrado ou ninguém é avisado, o ataque passa despercebido.

::left::

### ❌ Vulnerável

```java
try {
  login(user, senha);
} catch (Exception e) {
  // nada registrado
}
log.info("Login " + user + " " + senha);
```

::right::

### ✅ Seguro

```java
} catch (BadCredentialsException e) {
  log.warn("Falha de login user={} ip={}",
      user, req.getRemoteAddr());
  throw e;
}
// nunca logue senha, token ou cartão
```

<div class="tip col-span-2">

**Na prática:** SLF4J com Logback, logs centralizados (ELK, Grafana Loki…) e alertas para picos de falha de login.

</div>
