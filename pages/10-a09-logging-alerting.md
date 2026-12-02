---
layout: statement
class: risk-intro
---

<div class="ri-code">A09</div>

# Falhas de Log e Alerta

<div class="ri-en">Security Logging and Alerting Failures</div>

<div class="ri-move ri-same">= Continua em #9</div>

---

<div class="eyebrow">A09 · FALHAS DE LOG E ALERTA · CONTINUA #9</div>

# Boas práticas de log

<div class="grid grid-cols-2 gap-8 mt-6">
<div class="text-sm">

- **Centralize** em uma ferramenta de agregação: Graylog, Grafana Loki, Kibana…
- **Registre o que é crítico:** falhas seguidas de login, troca de senha que falhou, acesso negado, entrada inválida.
- **Seja específico.** "Falha inesperada", "Dados inválidos" e "Acesso negado" não ajudam ninguém.
- **Dashboards** em cima dos logs.
- **Alertas automáticos** quando um evento crítico se repete.

</div>
<div>

### Todo log de segurança responde

<div class="flex flex-col gap-2 mt-3 text-sm">
  <div class="item"><span class="code">Quem?</span> usuário, IP</div>
  <div class="item"><span class="code">Fez o quê?</span> ação</div>
  <div class="item"><span class="code">Onde?</span> recurso, endpoint</div>
  <div class="item"><span class="code">Quando?</span> data e hora</div>
  <div class="item"><span class="code">Deu certo?</span> sucesso ou falha</div>
</div>

</div>
</div>

<!--
Fluxo típico de ataque que passa despercebido: o atacante entra na rede, chega aos dados sensíveis e continua lá por meses, porque ninguém monitora nem recebe alerta. O problema não foi só a invasão, foi ninguém perceber.
-->


---

<div class="eyebrow">A09 · EM DIAGRAMAS</div>

# Sem monitoramento, o ataque continua

<div class="grid grid-cols-2 gap-8 mt-6 items-start">
<div>
  <img src="/img/a09-ataque.webp" alt="Atacante entra na rede, obtém dados sensíveis e continua sem ser detectado" class="fig h-44" />
  <div class="cap">O atacante entra, chega aos dados e continua lá, porque ninguém percebeu.</div>
</div>
<div>
  <img src="/img/a09-grafana.webp" alt="Dashboard no Grafana com métricas e logs" class="fig h-44" />
  <div class="cap">Dashboard no Grafana: logs viram gráficos e alertas que alguém de fato olha.</div>
</div>
</div>

---
layout: two-cols-header
---

<div class="eyebrow">A09 · FALHAS DE LOG E ALERTA · CONTINUA #9</div>

# Security Logging & Alerting Failures

Se nada é registrado ou ninguém é avisado, o ataque passa despercebido.

::left::

### ❌ Vulnerável

```java
try {
  login(user, senha);
} catch (Exception e) {
  // nada registrado
}
log.info("Login " + user + " " + senha);
```

::right::

### ✅ Seguro

```java
} catch (BadCredentialsException e) {
  log.warn("Falha de login user={} ip={}",
      user, req.getRemoteAddr());
  throw e;
}
// nunca logue senha, token ou cartão
```

<div class="tip col-span-2">

**Na prática:** SLF4J com Logback, logs centralizados (ELK, Grafana Loki…) e alertas para picos de falha de login.

</div>
