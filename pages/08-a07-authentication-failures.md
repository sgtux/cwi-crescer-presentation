---
layout: statement
class: risk-intro
---

<div class="ri-code">A07</div>

# Falhas de Autenticação

<div class="ri-en">Authentication Failures</div>

<div class="ri-move ri-same">= Continua em #7</div>

---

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

<div class="eyebrow">A07 · ATAQUES EM DIAGRAMAS</div>

# Como as senhas são atacadas

<div class="grid grid-cols-3 gap-4 mt-8 items-start">
  <div><img src="/img/a07-forca-bruta.webp" alt="Ferramenta dispara diversos logins até um funcionar" class="fig h-32" /><div class="cap"><b>Força bruta:</b> a ferramenta dispara milhares de logins até um funcionar.</div></div>
  <div><img src="/img/a07-credential-stuffing.webp" alt="Credenciais comprometidas testadas em vários sites" class="fig h-32" /><div class="cap"><b>Credential stuffing:</b> a mesma lista vazada testada em vários sites.</div></div>
  <div><img src="/img/a07-vazamento.webp" alt="Dados vazados circulando na deep web" class="fig h-32" /><div class="cap"><b>Vazamentos:</b> bases inteiras circulando na deep web.</div></div>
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
