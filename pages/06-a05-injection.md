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
