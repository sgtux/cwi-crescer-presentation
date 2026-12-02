---
layout: statement
class: risk-intro
---

<div class="ri-code">A10</div>

# Tratamento Inadequado de Erros

<div class="ri-en">Mishandling of Exceptional Conditions</div>

<div class="ri-move ri-new">★ Nova na lista</div>

---
layout: two-cols-header
---

<div class="eyebrow">A10 · TRATAMENTO INADEQUADO DE ERROS · NOVA</div>

# Exceções não tratadas contam segredos

Um erro sem tratamento devolve o stack trace inteiro para quem fez a requisição.

::left::

### ❌ O que o atacante recebeu

```text
HTTP 500 Internal Server Error
java.sql.SQLException: Invalid column...
  at com.microsoft.sqlserver.jdbc...
Server:   DESKTOP-CTF\SQLEXPRESS
Database: ctf_challenge_db
Driver:   SQL Server 2019
jdbc:sqlserver://localhost:1433;
  user=sa;password=Fl4g!2024
Path: C:\ctf\challenge\target\classes\
```

::right::

### ✅ Seguro

```java
@RestControllerAdvice
class ErrosGlobais {
  @ExceptionHandler(Exception.class)
  ResponseEntity<String> tratar(Exception e) {
    log.error("Erro não tratado", e);
    return ResponseEntity.status(500)
      .body("Erro ao processar a solicitação");
  }
}
```

<div class="tip col-span-2">

**Como mitigar:** mensagem genérica para o usuário e detalhe completo só no log · tratamento centralizado · rate limiting · liberar recursos (`finally`, try-with-resources) · testes de stress simulando condições anormais.

</div>

<!--
Com esse único erro o atacante descobriu o nome do servidor, o banco, a versão do SQL Server, o caminho da aplicação e a senha do usuário sa. Exemplo tirado de um CTF.
-->

---
layout: two-cols-header
---

<div class="eyebrow">A10 · TRATAMENTO INADEQUADO DE ERROS · NOVA</div>

# Mishandling of Exceptional Conditions

Quando algo dá errado, o sistema libera o acesso ou fica pela metade.

::left::

### ❌ Vulnerável

```java {5}
boolean podeAcessar(User u) {
  try {
    return authz.check(u);
  } catch (Exception e) {
    return true; // falha aberta!
  }
}
```

::right::

### ✅ Seguro

```java {5-6}
boolean podeAcessar(User u) {
  try {
    return authz.check(u);
  } catch (Exception e) {
    log.error("Falha na autorização", e);
    return false; // falha fechada
  }
}
```

<div class="tip col-span-2">

**Na prática:** `@ControllerAdvice` para respostas de erro genéricas, `@Transactional` para rollback e try-with-resources para liberar recursos.

</div>

<!--
Pergunta para o público: se o serviço de autorização cair, o seu sistema nega ou libera?
-->
