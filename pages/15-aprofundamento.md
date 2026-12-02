---
layout: statement
class: statement-amber
---

<div class="eyebrow">PARTE 2</div>

# Aprofundando

Cabeçalhos HTTP, criptografia e sessões: os detalhes que vão aparecer de novo na API Top 10.

<!--
Complemento do que vimos na primeira parte (A02, A04 e A07). Esses temas são a base para entender API2 (autenticação) e API8 (configuração).
-->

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

---

<div class="eyebrow">A02 · CABEÇALHOS EM DIAGRAMAS</div>

# CORS e HSTS

<div class="grid grid-cols-2 gap-8 mt-6 items-start">
<div>
  <img src="/img/a02-cors.webp" alt="Navegador bloqueia resposta de outra origem" class="fig h-60" />
  <div class="cap"><b>CORS:</b> o navegador bloqueia a resposta se o servidor não autorizar a origem do script.</div>
</div>
<div>
  <img src="/img/a02-hsts.webp" alt="Fluxo HTTP com redirecionamento e HSTS" class="fig h-60" />
  <div class="cap"><b>HSTS:</b> depois da primeira visita, o navegador nem tenta mais HTTP. Lista de preload: hstspreload.org</div>
</div>
</div>

---

<div class="eyebrow">A02 · CABEÇALHOS EM DIAGRAMAS</div>

# X-Frame-Options e CSP

<div class="grid grid-cols-2 gap-8 mt-6 items-start">
<div>
  <img src="/img/a02-x-frame-options.webp" alt="Comportamento de DENY e SAMEORIGIN em iframes" class="fig h-60" />
  <div class="cap"><b>X-Frame-Options:</b> <code>DENY</code> bloqueia qualquer iframe; <code>SAMEORIGIN</code> só libera para o mesmo site.</div>
</div>
<div>
  <img src="/img/a02-csp.webp" alt="Navegador só carrega recursos permitidos pela CSP" class="fig h-60" />
  <div class="cap"><b>CSP:</b> o navegador só carrega scripts e recursos das origens listadas na política.</div>
</div>
</div>

---

<div class="eyebrow">A04 · CHAVES</div>

# Simétrica, assimétrica… ou as duas

<div class="grid grid-cols-2 gap-8 mt-6">
<div class="step">

**Simétrica:** uma chave só, para cifrar e decifrar. Ex.: **AES**.

- Algoritmo simples e rápido
- Problema: como entregar a chave sem alguém interceptar?

</div>
<div class="step">

**Assimétrica:** par de chaves, pública e privada. Ex.: **RSA**.

- A chave pública pode ir para qualquer pessoa
- Mais lenta e pesada de processar

</div>
</div>

<div v-click class="mt-6">

**O HTTPS usa as duas:** o servidor mostra o certificado com a chave pública → navegador e servidor combinam uma chave de sessão com criptografia assimétrica → o resto da conversa vai cifrado com AES. Quem estiver no meio (*man in the middle*) só vê bytes embaralhados.

</div>

<!--
O material original mostra o fluxo clássico em que o navegador gera a chave aleatória e cifra com a chave pública do servidor (RSA, TLS 1.2). O TLS 1.3 usa troca Diffie-Hellman, mas a ideia é a mesma: assimétrica para combinar, simétrica para conversar.
-->


---

<div class="eyebrow">A04 · CHAVES EM DIAGRAMAS</div>

# Uma chave ou um par de chaves

<div class="grid grid-cols-2 gap-8 mt-6 items-start">
<div>
  <img src="/img/a04-simetrica.webp" alt="Origem e destino usam a mesma chave privada" class="fig h-52" />
  <div class="cap"><b>Simétrica:</b> a mesma chave cifra e decifra.</div>
</div>
<div>
  <img src="/img/a04-assimetrica.webp" alt="Alice cifra com a chave pública de Bob, Bob decifra com a privada" class="fig h-52" />
  <div class="cap"><b>Assimétrica:</b> Alice cifra com a chave <b>pública</b> do Bob; só a chave <b>privada</b> dele abre.</div>
</div>
</div>

---

<div class="eyebrow">A04 · AS DUAS JUNTAS</div>

# HTTPS

<img src="/img/a04-https.webp" alt="Browser e servidor conversando com um man in the middle no caminho" class="fig h-28 mt-4" />

<div class="text-sm mt-6">

1. Browser solicita a chave pública ao servidor.
2. Servidor entrega a chave pública para o browser.
3. Browser gera uma chave aleatória e a criptografa com a chave pública do servidor.
4. A chave gerada e criptografada é enviada para o servidor.
5. Servidor descriptografa utilizando a chave privada.
6. A comunicação passa a usar apenas a chave aleatória gerada (simétrica).

</div>

<div class="tip">O <i>man in the middle</i> vê tudo passar, mas sem a chave privada do servidor não consegue abrir a chave aleatória, e sem ela não lê nada.</div>

---

<div class="eyebrow">A04 · EXEMPLO REAL</div>

# Proton Mail: nem a empresa consegue ler

<img src="/img/a04-proton-mail.webp" alt="Explicação da criptografia de acesso zero do Proton Mail" class="fig h-36 mt-6" />

<div class="grid grid-cols-2 gap-8 mt-6 text-sm">
<div class="step">Os e-mails ficam guardados cifrados com a <b>chave pública</b> do dono da caixa. Só a <b>chave privada</b> dele abre.</div>
<div class="step">Resultado: mesmo com uma ordem judicial ou um vazamento do servidor, o conteúdo continua ilegível.</div>
</div>

---

<div class="eyebrow">A04 · HASH NA PRÁTICA</div>

# Tamanho fixo e colisão

<div class="grid grid-cols-2 gap-8 mt-6 items-start">
<div>
  <img src="/img/a04-hash-tamanhos.webp" alt="Saídas de MD5, SHA1 e SHA256 para 123 e 123asd" class="fig h-48" />
  <div class="cap">Mude uma letra e o hash muda inteiro, mas o <b>tamanho</b> é sempre o mesmo: 32 caracteres no MD5, 40 no SHA-1, 64 no SHA-256.</div>
</div>
<div>
  <img src="/img/a04-colisao.webp" alt="Duas entradas diferentes somando 1372" class="fig h-48" />
  <div class="cap"><b>Colisão</b> num "hash" de brinquedo que soma os blocos: entradas diferentes, mesma saída.</div>
</div>
</div>

---

<div class="eyebrow">A07 · DESAFIO</div>

# Qual é o problema deste token?

<div class="token">eyJpZCI6OCwibm9tZSI6ImJvYiIsImZ1bmNhbyI6Mn0K</div>

<div v-click class="mt-6">

```bash
$ echo eyJpZCI6OCwibm9tZSI6ImJvYiIsImZ1bmNhbyI6Mn0K | base64 -d
{"id":8,"nome":"bob","funcao":2}
```

</div>

<div v-click class="answer">

É só **base64**, sem assinatura. Basta trocar `"funcao":2` por `1`, codificar de novo e virar administrador. O servidor não tem como saber que o token foi alterado.

</div>

---

<div class="eyebrow">A07 · SESSÃO</div>

# O HTTP não lembra de você

Cada requisição é independente (*stateless*). A sessão é o mecanismo que liga uma requisição à anterior.

<div class="grid grid-cols-2 gap-x-6 gap-y-3 mt-6 text-sm">
  <div class="item"><span class="code">Basic Auth</span> <code>usuario:senha</code> em base64, em toda requisição. <code>YWxpY2U6cGFzc3dvcmQ=</code> = <code>alice:password</code>.</div>
  <div class="item"><span class="code">JWT</span> Token "transparente": o conteúdo é <b>público</b>, mas assinado (HMAC ou RSA). Nada de dado sensível dentro.</div>
  <div class="item"><span class="code">Token opaco</span> Um ID aleatório sem significado. O servidor consulta a quem ele pertence.</div>
  <div class="item"><span class="code">Cookies</span> Guardados pelo navegador e enviados em toda requisição. Use <code>HttpOnly</code>, <code>Secure</code> e <code>SameSite</code>.</div>
</div>

<div class="tip">

**Gerenciamento de sessão:** dá para encerrar a sessão de verdade? Existe estratégia para invalidar token? Token nunca vai na URL, porque acaba no histórico do navegador e nos logs. Para login social ou SSO, use **OAuth2/OpenID Connect** (`spring-boot-starter-oauth2-client`) em vez de inventar.

</div>


---

<div class="eyebrow">A07 · MECANISMOS DE SESSÃO</div>

# Basic Auth e token opaco

<div class="grid grid-cols-2 gap-8 mt-6 items-start">
<div>
  <img src="/img/a07-basic-auth.webp" alt="Fluxo do Basic Auth: 401, depois header Authorization Basic" class="fig h-56" />
  <div class="cap"><b>Basic Auth:</b> <code>YWxpY2U6cGFzc3dvcmQ=</code> é só <code>alice:password</code> em base64, enviado em toda requisição. Sem HTTPS, qualquer um lê.</div>
</div>
<div>
  <img src="/img/a07-token-opaco.webp" alt="Requisição de refresh token com um UUID" class="fig h-40" />
  <div class="cap"><b>Token opaco:</b> um valor aleatório sem significado. O servidor consulta a quem ele pertence e pode revogá-lo a qualquer momento.</div>
</div>
</div>

---

<div class="eyebrow">A07 · JSON WEB TOKEN</div>

# JWT por dentro

<img src="/img/a07-jwt.webp" alt="JWT dividido em header, payload e signature" class="fig h-32 mt-4" />

<div class="grid grid-cols-2 gap-6 mt-4 items-start">
<div class="text-sm">

**header.payload.signature**, cada parte em base64url.

- Header e payload são **públicos**: qualquer um decodifica.
- A assinatura é um **HMAC** (*Hash-based Message Authentication Code*) do header e do payload com uma chave secreta.
- Mudou um byte do payload? A assinatura não bate mais.

</div>
<div>

```java
var b64 = Base64.getUrlEncoder().withoutPadding();
String header  = b64.encodeToString(
    "{\"alg\":\"HS256\",\"typ\":\"JWT\"}".getBytes(UTF_8));
String payload = b64.encodeToString(
    "{\"sub\":\"123\",\"name\":\"Ana\"}".getBytes(UTF_8));

Mac mac = Mac.getInstance("HmacSHA256");
mac.init(new SecretKeySpec(segredo, "HmacSHA256"));
String assinatura = b64.encodeToString(mac.doFinal(
    (header + "." + payload).getBytes(UTF_8)));
```

</div>
</div>

---

<div class="eyebrow">A07 · OAUTH2</div>

# OAuth2: login sem entregar a senha

<img src="/img/a07-oauth2.webp" alt="Fluxo OAuth2 entre cliente, resource owner, authorization server e resource server" class="fig h-60 mt-4" />

<div class="tip">

O usuário autoriza no provedor (Google, Microsoft, GitHub…), a aplicação recebe um **access token** e usa esse token para acessar o recurso. A senha nunca passa pela sua aplicação. No Spring: `spring-boot-starter-oauth2-client` para login e `oauth2-resource-server` para proteger a API.

</div>

---

<div class="eyebrow">A07 · COOKIES</div>

# Cookies

<div class="grid grid-cols-2 gap-8 mt-6">
<div>

Guardados pelo navegador e **enviados em todas as requisições** para o mesmo site.

```http
HTTP/1.0 200 OK
Set-Cookie: SESSION=8f2a…; HttpOnly; Secure; SameSite=Lax
```

```http
GET /pagina HTTP/1.1
Cookie: SESSION=8f2a…
```

</div>
<div class="flex flex-col gap-3 text-sm">
  <div class="item"><span class="code">HttpOnly</span> JavaScript não lê o cookie. Um XSS não rouba a sessão.</div>
  <div class="item"><span class="code">Secure</span> Só trafega por HTTPS.</div>
  <div class="item"><span class="code">SameSite</span> Não vai em requisições de outros sites. Ajuda contra CSRF.</div>

```properties
server.servlet.session.cookie.http-only=true
server.servlet.session.cookie.secure=true
server.servlet.session.cookie.same-site=lax
```

</div>
</div>
