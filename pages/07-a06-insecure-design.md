---
layout: two-cols-header
---

<div class="eyebrow">A06 · DESIGN INSEGURO · DESCEU DE #4 PARA #6</div>

# Insecure Design

O código faz exatamente o que foi pedido — o problema é o que foi pedido.

::left::

### ❌ Vulnerável

```java
void aplicarCupom(Pedido p, String cod) {
  Cupom c = cupons.buscar(cod);
  p.desconto(c.getValor());
}
// o mesmo cupom funciona infinitas vezes
```

::right::

### ✅ Seguro

```java {3-5,7}
void aplicarCupom(Pedido p, String cod) {
  Cupom c = cupons.buscar(cod);
  if (c.expirado()
      || c.jaUsadoPor(p.cliente()))
    throw new CupomInvalidoException();
  p.desconto(c.getValor());
  c.registrarUso(p.cliente());
}
```

<div class="tip col-span-2">

**Na prática:** antes de codar, pergunte “como alguém poderia abusar disso?” e transforme as respostas em critérios de aceite e testes.

</div>
