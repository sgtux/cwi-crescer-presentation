<div class="eyebrow">A01 · QUEBRA DE CONTROLE DE ACESSO · CONTINUA #1</div>

# Autenticado não é autorizado

**Controle de acesso** define quem pode fazer o quê em cada recurso. A **quebra** acontece quando alguém contorna essa regra e chega a algo que não devia.

<div class="grid grid-cols-2 gap-4 mt-8">
  <div v-click class="step"><b>Pode abrir a tela?</b><br>Por exemplo, a listagem de usuários.</div>
  <div v-click class="step"><b>Pode ver quais registros?</b><br>Só os seus, os do time ou todos?</div>
  <div v-click class="step"><b>Pode ver quais campos?</b><br>CPF, salário e endereço não são para todo mundo.</div>
  <div v-click class="step"><b>Pode fazer quais ações?</b><br>Criar, editar, remover, aprovar…</div>
</div>

<!--
Cada pergunta é uma regra que precisa existir no back-end. Esconder o botão no front-end não é controle de acesso: a API continua lá.
-->


---

<div class="eyebrow">A01 · NA PRÁTICA</div>

# Como a quebra aparece

<div class="grid grid-cols-2 gap-8 mt-8 items-start">
<div>
  <img src="/img/a01-forced-browsing.webp" alt="Atacante acessa login.html e admin.html, ambos 200 OK" class="fig h-56" />
  <div class="cap"><b>Navegação forçada:</b> o atacante digita a URL da área de admin e o servidor responde 200 OK.</div>
</div>
<div>
  <img src="/img/a01-idor.webp" alt="Atacante troca Id=1234 por Id=1235 e recebe a conta de outra pessoa" class="fig h-56" />
  <div class="cap"><b>IDOR:</b> troca <code>Id=1234</code> por <code>Id=1235</code> e recebe a conta de outra pessoa.</div>
</div>
</div>

---

<div class="eyebrow">A01 · DESAFIO</div>

# Qual é o erro?

```java
@DeleteMapping("/carrinhos/{carrinhoId}/itens/{itemId}")
@PreAuthorize("hasRole('CLIENTE')")
ResponseEntity<Void> remover(@PathVariable Long carrinhoId,
                             @PathVariable Long itemId) {
  carrinhoRepository.removerItem(carrinhoId, itemId);
  return ResponseEntity.noContent().build();
}
```

<div v-click class="answer">

**IDOR** (Insecure Direct Object Reference): o código confere o **papel** (é cliente?), mas não o **dono** (o carrinho é dele?). Qualquer cliente remove itens do carrinho de qualquer outro, só trocando o `carrinhoId` na URL.

</div>

<!--
Deixe o público pensar antes de revelar. A correção é a mesma do próximo slide: buscar o carrinho filtrando pelo usuário logado.
-->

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

---
layout: two-cols-header
---

<div class="eyebrow">A01 · SERVER-SIDE REQUEST FORGERY (SSRF)</div>

# SSRF: o servidor faz a requisição pelo atacante

O atacante manda uma URL e o **seu servidor** a acessa, de dentro da rede, passando por firewall e autenticação.

::left::

### ❌ Vulnerável

```java
@GetMapping("/preview")
String preview(@RequestParam String url) {
  return rest.getForObject(url, String.class);
}
// url=http://localhost:8080/admin
// url=http://169.254.169.254/latest/meta-data/
```

::right::

### ✅ Seguro

```java
static final Set<String> PERMITIDOS =
    Set.of("api.parceiro.com.br");

URI uri = URI.create(url);
if (!"https".equals(uri.getScheme())
    || !PERMITIDOS.contains(uri.getHost()))
  throw new ResponseStatusException(BAD_REQUEST);
return rest.getForObject(uri, String.class);
```

<div class="tip col-span-2">

**Na prática:** use lista de destinos permitidos (nunca de bloqueados), não siga redirects e bloqueie na rede o acesso do app a IPs internos e ao endereço de metadados da nuvem.

</div>

<!--
169.254.169.254 é o serviço de metadados da AWS e de outras nuvens: pode devolver credenciais temporárias da máquina. Foi o caminho do vazamento da Capital One em 2019.
-->

---

<div class="eyebrow">A01 · SSRF NA PRÁTICA</div>

# O caminho do ataque

<img src="/img/a01-ssrf-exploracao.webp" alt="Usuário envia URL no campo foto; a aplicação busca recursos internos atrás do firewall" class="fig h-64 mt-6" />

<div class="tip">

**Exemplo:** o perfil aceita a URL de uma foto (`"foto": "https://www.google.com/imagem.png"`). O atacante troca por `http://localhost:8080/index.html` e o servidor busca, de dentro da rede, algo que o firewall nunca deixaria passar de fora.

</div>
