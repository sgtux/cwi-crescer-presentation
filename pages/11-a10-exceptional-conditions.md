---
layout: two-cols-header
---

<div class="eyebrow">A10 · TRATAMENTO INADEQUADO DE ERROS · NOVA</div>

# Mishandling of Exceptional Conditions

Quando algo dá errado, o sistema libera o acesso ou fica pela metade.

::left::

### ❌ Vulnerável

```java {5}
boolean podeAcessar(User u) {
  try {
    return authz.check(u);
  } catch (Exception e) {
    return true; // falha aberta!
  }
}
```

::right::

### ✅ Seguro

```java {5-6}
boolean podeAcessar(User u) {
  try {
    return authz.check(u);
  } catch (Exception e) {
    log.error("Falha na autorização", e);
    return false; // falha fechada
  }
}
```

<div class="tip col-span-2">

**Na prática:** `@ControllerAdvice` para respostas de erro genéricas, `@Transactional` para rollback e try-with-resources para liberar recursos.

</div>

<!--
Pergunta para o público: se o serviço de autorização cair, o seu sistema nega ou libera?
-->
