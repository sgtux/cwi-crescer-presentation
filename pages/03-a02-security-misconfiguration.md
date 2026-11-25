<div class="eyebrow">A02 · CONFIGURAÇÃO INSEGURA · SUBIU DE #5 PARA #2</div>

# Onde a configuração costuma falhar

<div class="grid grid-cols-2 gap-4 mt-8">
  <div v-click class="step"><b>Listagem de diretórios</b><br>O Apache vem com <code>Options Indexes</code>: sem um index.html, ele mostra todos os arquivos da pasta. Use <code>Options -Indexes</code>.</div>
  <div v-click class="step"><b>Storage público</b><br>Bucket S3 ou Firebase Storage aberto para leitura (ou escrita) por qualquer pessoa na internet.</div>
  <div v-click class="step"><b>Usuário e senha padrão</b><br>Tomcat <code>admin/admin</code>, SonarQube <code>admin/admin</code>, SQL Server <code>sa</code> sem senha. Existem listas públicas com centenas delas.</div>
  <div v-click class="step"><b>App rodando como root</b><br>Se o atacante conseguir ler um arquivo ou rodar um comando, vai fazer isso com poder total. Rode com um usuário sem privilégios.</div>
</div>

<!--
Lista de credenciais padrão usada no material: github.com/ihebski/DefaultCreds-cheat-sheet. Pergunte: quem já subiu um container com USER root no Dockerfile?
-->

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

---
layout: two-cols-header
---

<div class="eyebrow">A02 · XML EXTERNAL ENTITIES (XXE)</div>

# XXE: o XML que lê arquivos do servidor

O XML aceita "variáveis" (entidades) que podem apontar para arquivos ou URLs. Um parser mal configurado busca e devolve o conteúdo.

::left::

### ❌ Vulnerável

```xml
<?xml version="1.0"?>
<!DOCTYPE p [
  <!ENTITY xxe SYSTEM "file:///etc/passwd">
]>
<pedido><nome>&xxe;</nome></pedido>
```

```java
var f = DocumentBuilderFactory.newInstance();
Document doc = f.newDocumentBuilder()
    .parse(req.getInputStream());
```

::right::

### ✅ Seguro

```java
var f = DocumentBuilderFactory.newInstance();
f.setFeature(
  "http://apache.org/xml/features/"
  + "disallow-doctype-decl", true);
f.setXIncludeAware(false);
f.setExpandEntityReferences(false);
Document doc = f.newDocumentBuilder()
    .parse(req.getInputStream());
```

<div class="tip col-span-2">

**Na prática:** desligue DTD em todo parser XML (DOM, SAX, StAX, JAXB). Com `SYSTEM "http://…"` o mesmo ataque vira SSRF; em alguns ambientes, até execução de comandos.

</div>

---

<div class="eyebrow">A02 · CROSS-SITE REQUEST FORGERY (CSRF)</div>

# CSRF: o navegador da vítima faz o ataque

<div class="grid grid-cols-2 gap-8 mt-6">
<div>

1. A vítima está logada no banco; o cookie de sessão está no navegador.
2. Ela abre um link ou site do atacante.
3. A página dispara um `POST /transferir` para o banco.
4. O navegador anexa o cookie sozinho e o banco aceita.

</div>
<div>

**A defesa: token CSRF.** O servidor gera um valor aleatório por sessão e exige que ele venha em cada `POST`. O site do atacante não consegue ler esse valor.

```java
// o Spring Security já liga isso por padrão
http.csrf(Customizer.withDefaults());
```

</div>
</div>

<div class="tip">

**Cuidado:** `csrf.disable()` só é seguro em API stateless que autentica por header (`Authorization: Bearer`), sem cookie. Cookies com `SameSite=Lax` ou `Strict` ajudam como segunda camada.

</div>

---

<div class="eyebrow">A02 · CABEÇALHOS HTTP</div>

# Cabeçalhos de segurança

<div class="grid grid-cols-2 gap-x-6 gap-y-3 mt-6 text-sm">
  <div class="item"><span class="code">CORS</span> Diz quais <b>outros sites</b> podem chamar a sua API pelo navegador. Nunca <code>*</code> com credenciais.</div>
  <div class="item"><span class="code">HSTS</span> Obriga o navegador a usar sempre HTTPS, mesmo se alguém digitar <code>http://</code>.</div>
  <div class="item"><span class="code">X-Frame-Options</span> Impede que sua página seja carregada num iframe de outro site (clickjacking).</div>
  <div class="item"><span class="code">CSP</span> Lista de onde scripts, estilos e imagens podem vir. Barreira forte contra XSS.</div>
</div>

```java
http.headers(h -> h
    .httpStrictTransportSecurity(hsts -> hsts
        .includeSubDomains(true).maxAgeInSeconds(31536000))
    .frameOptions(f -> f.deny())
    .contentSecurityPolicy(csp -> csp
        .policyDirectives("default-src 'self'")))
  .cors(Customizer.withDefaults()); // origens num CorsConfigurationSource
```

<!--
HSTS preload: hstspreload.org permite que o domínio já venha "só HTTPS" embutido no navegador. Mostre os cabeçalhos de um site real no DevTools, aba Network.
-->
