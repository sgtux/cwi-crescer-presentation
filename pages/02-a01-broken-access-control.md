---
layout: statement
class: risk-intro
---

<div class="ri-code">A01</div>

# Quebra de Controle de Acesso

<div class="ri-en">Broken Access Control</div>

<div class="ri-move ri-same">= Continua em #1</div>

---

<div class="eyebrow">A01 · QUEBRA DE CONTROLE DE ACESSO · CONTINUA #1</div>

# Autenticado não é autorizado

**Controle de acesso** define quem pode fazer o quê em cada recurso. A **quebra** acontece quando alguém contorna essa regra e chega a algo que não devia.

<div class="grid grid-cols-[3fr_2fr] gap-6 mt-3 items-center">
<img src="/img/a01-listagem-usuarios.webp" alt="Tela de listagem de usuários com nome, e-mail, status, nível e ações" class="fig h-82" />
<div class="flex flex-col gap-2 text-sm compact-steps">
  <div v-click class="step"><b>Pode abrir a tela?</b><br>Por exemplo, a listagem de usuários.</div>
  <div v-click class="step"><b>Pode ver quais registros?</b><br>Só os seus, os do time ou todos?</div>
  <div v-click class="step"><b>Pode ver quais campos?</b><br>CPF, salário e endereço não são para todo mundo.</div>
  <div v-click class="step"><b>Pode adicionar, remover ou editar?</b><br>Cada operação precisa da sua própria checagem.</div>
  <div v-click class="step"><b>Pode fazer quais ações?</b><br>Aprovar, exportar, mudar o nível de acesso…</div>
</div>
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

```java {2,4,6}
@GetMapping("/pedidos/{id}")
@PreAuthorize("hasRole('CLIENTE')")
Pedido buscar(@PathVariable Long id,
    @AuthenticationPrincipal Usuario user) {
  return repo
      .findByIdAndUserId(id, user.getId())
      .orElseThrow(NotFoundException::new);
}
```

<div class="tip col-span-2">

**Na prática:** `@PreAuthorize` confere o **papel** (é cliente?), mas só o filtro pelo usuário logado confere o **dono** (o pedido é dele?). Use os dois.

</div>

<!--
Mostre o ataque: logado como cliente A, troque /pedidos/1234 por /pedidos/1235. Estar autenticado não significa estar autorizado.
-->

---
layout: two-cols-header
---

<div class="eyebrow">A01 · SERVER-SIDE REQUEST FORGERY (SSRF)</div>

# SSRF: o servidor faz a requisição pelo atacante

Desde 2025 faz parte do A01. Acontece quando `RestTemplate` ou `WebClient` chamam uma URL vinda do usuário. Ex.: a URL da **foto de perfil**, que o **seu servidor** baixa de dentro da rede, passando por firewall e autenticação.

::left::

### ❌ Vulnerável

```java
@PostMapping("/perfil/foto")
void trocarFoto(@RequestParam String url,
                Principal user) {
  byte[] img =
      rest.getForObject(url, byte[].class);
  fotos.salvar(user.getName(), img);
}
// url=http://localhost:8080/admin
// url=http://169.254.169.254/latest/meta-data/
// a resposta vira a "foto" do atacante
```

::right::

### ✅ Seguro

```java
static final Set<String> PERMITIDOS =
    Set.of("i.imgur.com", "secure.gravatar.com");

URI uri = URI.create(url);
if (!"https".equals(uri.getScheme())
    || !PERMITIDOS.contains(uri.getHost()))
  throw new ResponseStatusException(BAD_REQUEST);
byte[] img = rest.getForObject(uri, byte[].class);
validarImagem(img); // é PNG/JPEG? tamanho ok?
```

<div class="tip col-span-2">

**Na prática:** prefira **upload** da foto a receber URL. Se precisar de URL: lista de permitidos, sem seguir redirects, e bloqueie na rede IPs internos e o endereço de metadados da nuvem.

</div>

<!--
Cenário comum: "use uma foto da internet como avatar". O servidor baixa o que estiver na URL e salva como foto. Se o atacante manda http://localhost:8080/admin ou o endereço de metadados, o servidor busca isso de dentro da rede, e o atacante vê o conteúdo ao abrir a própria foto de perfil (ou pela mensagem de erro).

169.254.169.254 é o serviço de metadados da AWS e de outras nuvens: pode devolver credenciais temporárias da máquina. Foi o caminho do vazamento da Capital One em 2019.

TODO (lab): montar este exemplo no lab/CTF. Endpoint de trocar a foto de perfil por URL, e o desafio é usar essa URL para ler um arquivo do servidor (ex.: url=file:///etc/passwd) ou um endpoint interno, e ver o conteúdo ao abrir a própria foto. Obs.: para file:// funcionar, o lab precisa baixar com new URL(url).openStream(); o RestTemplate só aceita http/https.
-->

---

<div class="eyebrow">A01 · SSRF NA PRÁTICA</div>

# O caminho do ataque

<img src="/img/a01-ssrf-exploracao.webp" alt="Usuário envia URL no campo foto; a aplicação busca recursos internos atrás do firewall" class="fig h-64 mt-6" />

<div class="tip">

**Exemplo:** o perfil aceita a URL de uma foto (`"foto": "https://www.google.com/imagem.png"`). O atacante troca por `http://localhost:8080/index.html` e o servidor busca, de dentro da rede, algo que o firewall nunca deixaria passar de fora.

</div>
