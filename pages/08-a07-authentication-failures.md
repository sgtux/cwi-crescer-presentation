<div class="eyebrow">A07 · FALHAS DE AUTENTICAÇÃO · CONTINUA #7</div>

# Quem é você, e como você prova?

<div class="grid grid-cols-2 gap-4 mt-6">
  <div class="step"><b>Identificação</b><br>Dizer quem é, de forma única. Ex.: id, e-mail, CPF.</div>
  <div class="step"><b>Autenticação</b><br>Provar que é mesmo quem diz ser. Ex.: senha, token, MFA.</div>
</div>

<div class="grid grid-cols-3 gap-4 mt-8 text-sm">
  <div v-click class="item"><span class="code">Força bruta</span> Tentativa e erro, com ferramenta, até acertar a senha. Com dicionário, testa as senhas mais comuns primeiro.</div>
  <div v-click class="item"><span class="code">Credential stuffing</span> Senhas vazadas de um site são testadas em outros. Funciona porque as pessoas repetem senha.</div>
  <div v-click class="item"><span class="code">Vazamentos</span> Bases vazadas circulam na deep web; e-mail e senha são o que o atacante mais procura.</div>
</div>

---

<div class="eyebrow">A07 · BOAS PRÁTICAS</div>

# Checklist de autenticação

<div class="grid grid-cols-2 gap-x-8 gap-y-3 mt-6 text-sm">
  <div class="item">Senhas com 8 caracteres ou mais</div>
  <div class="item">Rejeitar as 10.000 senhas mais usadas</div>
  <div class="item">MFA, principalmente em contas importantes</div>
  <div class="item">Limite de tentativas também no código de MFA</div>
  <div class="item">Captcha contra ataques automatizados</div>
  <div class="item">Pedir a senha atual para trocar a senha</div>
  <div class="item">Link de recuperação vale uma vez só</div>
  <div class="item">Ao recuperar a senha, derrubar as sessões abertas</div>
</div>

<!--
Caso do Facebook: um pesquisador descobriu que o código de 6 dígitos da recuperação de senha em um subdomínio beta não tinha limite de tentativas. Bastava testar o milhão de combinações.
-->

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
