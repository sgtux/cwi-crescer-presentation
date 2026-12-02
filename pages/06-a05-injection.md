---
layout: statement
class: risk-intro
---

<div class="ri-code">A05</div>

# Injeção

<div class="ri-en">Injection</div>

<div class="ri-move ri-down">↓ Desceu de #3 para #5</div>

---

<div class="eyebrow">A05 · INJEÇÃO · DESCEU DE #3 PARA #5</div>

# Como uma injeção acontece

Dado não confiável, vindo do cliente, é enviado ao interpretador **como parte de um comando**.

<div class="grid grid-cols-2 gap-8 mt-6">
<div>

```text
GET /usuario?id=1
```

```java
String sql = "SELECT id, usuario, senha "
    + "FROM usuarios WHERE id = "
    + request.getParameter("id");
```

</div>
<div v-click>

```text
GET /usuario?id=1 or 1=1
```

```sql
SELECT id, usuario, senha
FROM usuarios WHERE id = 1 or 1=1
-- 1=1 é sempre verdade: volta a tabela inteira
```

</div>
</div>

<div v-click class="tip">

**E escapar aspas?** Trocar `'` por `''` (`gabriel d'' rosa`) parece resolver, mas depende do banco, do encoding e de lembrar em todo lugar. A correção recomendada é a parametrização, no próximo slide.

</div>

---
layout: two-cols-header
---

<div class="eyebrow">A05 · INJEÇÃO · DESCEU DE #3 PARA #5</div>

# Injection

Dado do usuário vira comando: no banco, no shell, no navegador ou num LLM.

::left::

### ❌ Vulnerável

```java
String sql = "SELECT * FROM users "
    + "WHERE email = '" + email + "'";
stmt.executeQuery(sql);
// email = ' OR '1'='1
```

::right::

### ✅ Seguro

```java
String sql = "SELECT * FROM users "
    + "WHERE email = ?";
PreparedStatement ps =
    conn.prepareStatement(sql);
ps.setString(1, email);
ResultSet rs = ps.executeQuery();
```

<div class="tip col-span-2">

**Na prática:** no JPA, use parâmetros (`:email`) e nunca concatene em `@Query`. Contra XSS, use `th:text`, não `th:utext`. Nunca passe entrada para `Runtime.exec`.

</div>

<!--
Com PreparedStatement o banco recebe consulta e valor separados. A mesma ideia vale para prompt injection em apps com LLM.
-->

---
layout: two-cols-header
---

<div class="eyebrow">A05 · OUTROS INTERPRETADORES</div>

# Mesma falha, outros alvos

::left::

### NoSQL (MongoDB)

```java
// ❌ JSON montado com texto do usuário
String q = "{ usuario: '" + usuario
    + "', senha: '" + senha + "' }";
mongo.findOne(new BasicQuery(q), User.class);
// senha = ', senha: { $ne: null }, x: '

// ✅ critérios tipados
mongo.findOne(query(where("usuario").is(usuario)
    .and("senha").is(senha)), User.class);
```

::right::

### Comando do sistema (shell)

```java
// ❌ o shell interpreta ; | && $( )
Runtime.getRuntime().exec(new String[] {
    "bash", "-c", "ping -c 1 " + ip });
// ip = 8.8.8.8; cat /etc/passwd

// ✅ valida e chama sem shell
if (!ip.matches("^[0-9.]{7,15}$"))
  throw new IllegalArgumentException();
new ProcessBuilder("ping", "-c", "1", ip)
    .start();
```

<!--
O $ne ("não igual a") transforma a checagem de senha em "qualquer senha que não seja nula". No exemplo de shell, sem o bash no meio, o ";" vira só parte de um argumento inválido.
-->

---
layout: two-cols-header
---

<div class="eyebrow">A05 · CROSS-SITE SCRIPTING (XSS)</div>

# XSS: script do atacante no navegador da vítima

**Refletido** (volta direto da URL) · **Armazenado** (fica salvo no banco) · **DOM** (montado pelo próprio JavaScript)

::left::

### ❌ Vulnerável

```js
// /busca?pesquisa=<img src=x onerror=alert(1)>
const pesquisa = params.get('pesquisa');
resultado.innerHTML =
  'Você pesquisou por: ' + pesquisa;
```

::right::

### ✅ Seguro

```js
resultado.textContent =
  'Você pesquisou por: ' + pesquisa;
// texto é texto: o navegador não executa
```

<div class="tip col-span-2">

**Na prática:** React, Vue, Angular e Thymeleaf (`th:text`) já escapam por padrão. O risco está nas saídas de emergência: `dangerouslySetInnerHTML`, `v-html`, `bypassSecurityTrust…`, `th:utext`. Some a isso um `Content-Security-Policy` bem configurado.

</div>
