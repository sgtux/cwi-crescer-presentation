---
layout: two-cols-header
---

<div class="eyebrow">A07 · FALHAS DE AUTENTICAÇÃO · CONTINUA #7</div>

# Authentication Failures

O sistema não confirma bem quem é o usuário — ou não protege a sessão.

::left::

### ❌ Vulnerável

```java
// login feito “na mão”
if (user.getSenha().equals(senha)) {
  session.setAttribute("user", user);
}
// texto puro, sem limite de tentativas
```

::right::

### ✅ Seguro

```java
// deixe o Spring Security cuidar
http
  .formLogin(Customizer.withDefaults())
  .sessionManagement(s -> s
    .sessionFixation().migrateSession())
  .logout(l -> l
    .invalidateHttpSession(true));
```

<div class="tip col-span-2">

**Na prática:** não implemente login do zero. Use Spring Security, senhas com BCrypt, limite de tentativas e MFA nas contas importantes.

</div>
