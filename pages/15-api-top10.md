---
layout: statement
class: statement-amber
---

<div class="eyebrow">PARTE 2</div>

# OWASP API Security Top 10

Edição 2023, a mais recente.

---

<div class="eyebrow">POR QUE UMA LISTA SÓ PARA APIS</div>

# A API expõe a lógica e os dados direto

O front-end deixa de ser barreira: quem tem o token chama qualquer endpoint, com qualquer ID e qualquer campo. Por isso o risco nº 1 é de autorização, não de injeção.

<div class="grid grid-cols-2 gap-x-6 gap-y-2 mt-6 text-sm">
  <div class="item"><span class="code">API1</span> Broken Object Level Authorization <span class="tag">≈ A01</span></div>
  <div class="item"><span class="code">API6</span> Unrestricted Access to Sensitive Business Flows</div>
  <div class="item"><span class="code">API2</span> Broken Authentication <span class="tag">≈ A07</span></div>
  <div class="item"><span class="code">API7</span> Server Side Request Forgery <span class="tag">≈ A01</span></div>
  <div class="item"><span class="code">API3</span> Broken Object Property Level Authorization</div>
  <div class="item"><span class="code">API8</span> Security Misconfiguration <span class="tag">≈ A02</span></div>
  <div class="item"><span class="code">API4</span> Unrestricted Resource Consumption</div>
  <div class="item"><span class="code">API9</span> Improper Inventory Management</div>
  <div class="item"><span class="code">API5</span> Broken Function Level Authorization <span class="tag">≈ A01</span></div>
  <div class="item"><span class="code">API10</span> Unsafe Consumption of APIs</div>
</div>

<div class="tip">As marcadas com ≈ já vimos no Top 10 web. O foco aqui são as que só aparecem nesta lista.</div>

---

<div class="eyebrow">API1 · BOLA</div>

# Broken Object Level Authorization

É o IDOR da A01, e é o risco nº 1 em APIs: o endpoint recebe o ID de um objeto e não confere se ele pertence a quem está chamando.

<div class="grid grid-cols-3 gap-4 mt-8 text-sm">
  <div v-click class="step"><b>Está em todo lugar</b><br><code>/contas/{id}</code>, <code>/pedidos/{id}/nota</code>, <code>?usuarioId=</code>, IDs dentro do JSON do corpo…</div>
  <div v-click class="step"><b>UUID não resolve</b><br>Dificulta adivinhar, mas IDs vazam em URLs, logs e respostas de outros endpoints. Não substitui a checagem.</div>
  <div v-click class="step"><b>A correção</b><br>Filtrar pelo usuário logado na consulta (<code>findByIdAndDono</code>) em todo endpoint que recebe um ID.</div>
</div>

---
layout: two-cols-header
---

<div class="eyebrow">API3 · BOPLA</div>

# Broken Object Property Level Authorization

O usuário pode acessar o objeto, mas não **todos os campos** dele. Junta dois problemas antigos: expor dados demais e *mass assignment*.

::left::

### ❌ Vulnerável

```java
@PutMapping("/me")
Usuario atualizar(@RequestBody Usuario u,
                  Principal p) {
  u.setId(idDe(p));
  return repo.save(u);
}
// {"nome":"Ana","admin":true}  → vira admin
// resposta devolve senhaHash, cpf, ...
```

::right::

### ✅ Seguro

```java
record AtualizarPerfil(String nome,
                       String telefone) {}
record PerfilResposta(String nome,
                      String email) {}

@PutMapping("/me")
PerfilResposta atualizar(
    @RequestBody @Valid AtualizarPerfil in,
    Principal p) { /* copia só esses campos */ }
```

<div class="tip col-span-2">

**Na prática:** nunca use a entidade JPA como entrada ou saída da API. DTOs de entrada e de saída deixam explícito o que pode ser lido e o que pode ser alterado.

</div>

---
layout: two-cols-header
---

<div class="eyebrow">API5 · BFLA</div>

# Broken Function Level Authorization

O usuário comum consegue chamar uma **função** que não é para ele, geralmente de administração. Basta adivinhar a rota ou trocar o método HTTP.

::left::

### ❌ Vulnerável

```java
@RestController
@RequestMapping("/api/usuarios")
class UsuarioController {
  @GetMapping("/{id}")  Usuario ver(...)
  // "o botão só aparece para admin"
  @DeleteMapping("/{id}") void remover(...)
}
```

::right::

### ✅ Seguro

```java
// negar por padrão, liberar por regra
http.authorizeHttpRequests(a -> a
  .requestMatchers("/api/admin/**")
      .hasRole("ADMIN")
  .requestMatchers(DELETE, "/api/**")
      .hasRole("ADMIN")
  .anyRequest().authenticated());
```

<div class="tip col-span-2">

**Na prática:** separe as rotas administrativas, negue por padrão e teste o acesso com um usuário comum, não só com o admin.

</div>

---

<div class="eyebrow">API4 · API6 · ABUSO</div>

# Consumo sem limite e fluxos de negócio

<div class="grid grid-cols-2 gap-8 mt-6">
<div>

### API4 · Recursos sem limite

Sem limite de tamanho, quantidade ou frequência, um cliente derruba a API ou gera uma conta alta no provedor (SMS, e-mail, IA).

```java
int tamanho = Math.min(size, 100);
Pageable pg = PageRequest.of(page, tamanho);
```

Rate limit por usuário e IP (Bucket4j ou no gateway), timeout e tamanho máximo de upload.

</div>
<div>

### API6 · Fluxos sensíveis

O endpoint funciona como esperado, mas automatizado em escala vira problema de negócio:

- bots comprando todo o estoque de ingressos
- criar milhares de contas para ganhar o bônus
- disparar reservas para bloquear a agenda

Defesa: identificar o fluxo crítico e limitar por cliente, com captcha, verificação de dispositivo e detecção de padrão humano.

</div>
</div>

---

<div class="eyebrow">API9 · API10 · O QUE ESTÁ AO REDOR</div>

# Inventário e consumo de terceiros

<div class="grid grid-cols-2 gap-8 mt-6">
<div>

### API9 · Inventário

Você não protege o que não sabe que existe.

- `/v1` esquecida, sem as correções da `/v2`
- ambiente de homologação público com dados reais
- Swagger aberto em produção

```properties
# application-prod.properties
springdoc.api-docs.enabled=false
springdoc.swagger-ui.enabled=false
```

</div>
<div>

### API10 · Consumo inseguro

Os devs confiam mais na resposta de um parceiro do que na entrada do usuário. O atacante sabe disso.

- Valide a resposta do terceiro como se fosse entrada do usuário
- Só HTTPS, com timeout e limite de tamanho
- Não siga redirects às cegas
- Não guarde nem execute o que veio de fora sem validar

</div>
</div>
