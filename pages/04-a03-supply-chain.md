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
