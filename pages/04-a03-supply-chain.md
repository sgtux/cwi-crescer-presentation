<div class="eyebrow">A03 · FALHAS NA CADEIA DE SUPRIMENTOS · NOVA</div>

# O código que você não escreveu

Componentes são pedaços prontos de código usados para montar o software: bibliotecas, frameworks, pacotes. Spring Boot, React, Angular, Django…

<div class="grid grid-cols-2 gap-8 mt-8">
<div v-click>

### Problemas em componentes

<div class="grid grid-cols-2 gap-2 mt-3 text-sm">
  <div class="item">Vulneráveis</div>
  <div class="item">Desatualizados</div>
  <div class="item">Descontinuados</div>
  <div class="item">Sabotados</div>
</div>

</div>
<div v-click>

### Casos reais

<div class="flex flex-col gap-2 mt-3 text-sm">
  <div class="item"><span class="code">Log4Shell</span> RCE em uma das libs Java mais usadas</div>
  <div class="item"><span class="code">ua-parser-js</span> Conta do autor invadida; versão com minerador e ladrão de senhas</div>
  <div class="item"><span class="code">node-ipc</span> O próprio autor sabotou a lib (protestware)</div>
</div>

</div>
</div>

<!--
Os objetivos de um componente comprometido costumam ser: roubar credenciais, minerar criptomoeda ou derrubar o sistema (negação de serviço).
-->

---

<div class="eyebrow">A03 · COMO VERIFICAR</div>

# Esse componente é seguro?

<div class="grid grid-cols-2 gap-8 mt-6">
<div>

### Consulte antes de adicionar

- **GitHub Security Advisories:** aba *Security* do repositório
- **CVE Details / NVD / OSV:** histórico de vulnerabilidades da lib
- O projeto ainda é mantido? Quando saiu a última versão?

</div>
<div>

### Automatize com SCA

*Software Composition Analysis* compara suas dependências com bases de CVEs.

- **OWASP Dependency-Check** (Maven e Gradle)
- **npm audit** e **yarn audit**
- **Dependabot** ou **Renovate**: abrem PR de atualização sozinhos

</div>
</div>

---
layout: two-cols-header
---

<div class="eyebrow">A03 · FALHAS NA CADEIA DE SUPRIMENTOS · NOVA</div>

# Software Supply Chain Failures

O risco vem do código que você não escreveu: dependências, plugins e build.

::left::

### ❌ Vulnerável

```xml
<dependency>
  <groupId>org.apache.logging.log4j</groupId>
  <artifactId>log4j-core</artifactId>
  <version>2.14.1</version> <!-- Log4Shell -->
</dependency>
```

::right::

### ✅ Seguro

```bash
# procurar CVEs conhecidas
mvn org.owasp:dependency-check-maven:check
# ver versões mais novas
mvn versions:display-dependency-updates
# entender de onde veio cada lib
mvn dependency:tree
```

<div class="tip col-span-2">

**Na prática:** ative Dependabot ou Renovate, gere um SBOM com o plugin CycloneDX e desconfie de pacotes com nome parecido com um famoso.

</div>

<!--
Log4Shell (2021) é o exemplo perfeito para Java. A categoria amplia a antiga “componentes vulneráveis”: inclui pacotes maliciosos, build e pipeline de CI comprometidos.
-->
