---
layout: two-cols-header
---

<div class="eyebrow">A02 · CONFIGURAÇÃO INSEGURA · SUBIU DE #5 PARA #2</div>

# Security Misconfiguration

O código está certo, mas a configuração deixa portas abertas.

::left::

### ❌ Vulnerável

```properties
# application.properties (produção)
server.error.include-stacktrace=always
management.endpoints.web.exposure.include=*
spring.datasource.password=admin123
```

::right::

### ✅ Seguro

```properties
# application-prod.properties
server.error.include-stacktrace=never
management.endpoints.web.exposure.include=health
spring.datasource.password=${DB_PASSWORD}
```

<div class="tip col-span-2">

**Na prática:** perfis separados por ambiente, Actuator restrito, segredos fora do repositório e os cabeçalhos de segurança do Spring Security ligados.

</div>

<!--
Foi a maior subida da edição 2025. Mostre o que /actuator/env ou /actuator/heapdump podem vazar quando expostos.
-->
