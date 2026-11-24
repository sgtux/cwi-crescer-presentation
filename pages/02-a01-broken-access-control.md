---
layout: two-cols-header
---

<div class="eyebrow">A01 · QUEBRA DE CONTROLE DE ACESSO · CONTINUA #1</div>

# Broken Access Control

O usuário consegue ver ou mexer em dados que não são dele.

::left::

### ❌ Vulnerável

```java
@GetMapping("/pedidos/{id}")
Pedido buscar(@PathVariable Long id) {
  return repo.findById(id)
      .orElseThrow();
}
// qualquer usuário logado vê
// o pedido de qualquer cliente
```

::right::

### ✅ Seguro

```java {3,5}
@GetMapping("/pedidos/{id}")
Pedido buscar(@PathVariable Long id,
              Principal user) {
  return repo
      .findByIdAndDono(id, user.getName())
      .orElseThrow(NotFoundException::new);
}
```

<div class="tip col-span-2">

**Na prática:** use Spring Security (`@PreAuthorize`) e sempre filtre pelo usuário logado. Em 2025, SSRF entrou aqui: não deixe `RestTemplate` ou `WebClient` chamar URLs vindas do usuário.

</div>

<!--
Mostre o ataque: logado como cliente A, troque /pedidos/1234 por /pedidos/1235. Estar autenticado não significa estar autorizado.
-->
