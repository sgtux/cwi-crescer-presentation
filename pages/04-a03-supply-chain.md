---
layout: statement
class: risk-intro
---

<div class="ri-code">A03</div>

# Falhas na Cadeia de Suprimentos

<div class="ri-en">Software Supply Chain Failures</div>

<div class="ri-move ri-new">★ Nova na lista</div>

---

<div class="eyebrow">A03 · FALHAS NA CADEIA DE SUPRIMENTOS · NOVA</div>

# O código que você não escreveu

Componentes são pedaços prontos de código usados para montar o software: bibliotecas, frameworks, pacotes.

<div class="logos mt-3">
  <img src="/img/logo-spring-boot.webp" alt="Spring Boot" />
  <img src="/img/logo-react.webp" alt="React" />
  <img src="/img/logo-angular.webp" alt="Angular" />
  <img src="/img/logo-vue.webp" alt="Vue" />
  <img src="/img/logo-jquery.webp" alt="jQuery" />
  <img src="/img/logo-dotnet.webp" alt=".NET" />
  <img src="/img/logo-laravel.webp" alt="Laravel" />
  <img src="/img/logo-django.webp" alt="Django" />
</div>

<div class="grid grid-cols-2 gap-8 mt-4">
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

<div class="eyebrow">A03 · NAS NOTÍCIAS</div>

# Quando o componente vira a ameaça

<div class="grid grid-cols-3 gap-4 mt-6">
  <div><img src="/img/a03-log4j.webp" alt="Logo do Log4j" class="fig h-28" /><div class="cap"><b>Log4Shell (2021):</b> execução remota de código numa das libs Java mais usadas.</div></div>
  <div><img src="/img/a03-colors-faker.webp" alt="Notícia sobre sabotagem do colors.js e faker.js" class="fig h-28" /><div class="cap"><b>colors.js e faker.js (2022):</b> o próprio autor sabotou as libs.</div></div>
  <div><img src="/img/a03-protestware.webp" alt="Notícia sobre protestware" class="fig h-28" /><div class="cap"><b>Protestware:</b> desenvolvedores sabotando o próprio código, como no node-ipc.</div></div>
  <div><img src="/img/a03-ua-parser.webp" alt="Notícia sobre o ua-parser-js sequestrado" class="fig h-28" /><div class="cap"><b>ua-parser-js (2021):</b> conta do autor invadida; versão com minerador.</div></div>
  <div><img src="/img/a03-github-npm-accounts.webp" alt="Notícia sobre credenciais de 100 mil contas do npm" class="fig h-28" /><div class="cap"><b>npm (2022):</b> dados de login de 100 mil contas roubados.</div></div>
  <div><img src="/img/a03-npm.webp" alt="Logo do npm" class="fig h-28" /><div class="cap">Repositórios públicos são o alvo: um pacote comprometido chega a milhares de projetos.</div></div>
</div>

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

<div class="eyebrow">A03 · ONDE OLHAR</div>

# Na prática

<div class="grid grid-cols-3 gap-4 mt-6 items-start">
  <div><img src="/img/a03-github-advisories.webp" alt="Aba Security Advisories de um repositório no GitHub" class="fig h-52" /><div class="cap"><b>GitHub:</b> aba <i>Security → Advisories</i> do repositório.</div></div>
  <div><img src="/img/a03-cve-details.webp" alt="Lista de vulnerabilidades do Log4j no CVE Details" class="fig h-52" /><div class="cap"><b>CVE Details:</b> histórico de vulnerabilidades e nota CVSS de cada uma.</div></div>
  <div><img src="/img/a03-npm-audit.webp" alt="Saída do npm audit com vulnerabilidades encontradas" class="fig h-52" /><div class="cap"><b>npm audit:</b> 122 vulnerabilidades, 14 críticas, num projeto comum.</div></div>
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

---

<div class="eyebrow">A03 · SBOM · SOFTWARE BILL OF MATERIALS</div>

# A lista de ingredientes do software

Um inventário de tudo que entra na aplicação: cada biblioteca, direta ou transitiva, com versão e licença.

<div class="grid grid-cols-3 gap-4 mt-4 text-sm">
<div>

**1. Gerar no build**

```bash
mvn org.cyclonedx:\
cyclonedx-maven-plugin:\
makeAggregateBom

# gera target/bom.json
```

</div>
<div v-click>

**2. O arquivo**

```json
{
  "bomFormat": "CycloneDX",
  "components": [{
    "type": "library",
    "name": "log4j-core",
    "version": "2.14.1",
    "purl": "pkg:maven/…
      /log4j-core@2.14.1"
  }]
}
```

<div class="cap mt-2">Um bloco por biblioteca, com versão, licença e hash.</div>

</div>
<div v-click>

**3. Cruzar com CVEs**

```bash
trivy sbom target/bom.json
```

```text
log4j-core  CVE-2021-44228
CRITICAL    2.14.1 → 2.15.0
```

<div class="cap mt-2">Ou suba o <b>bom.json</b> no OWASP Dependency-Track: ele avisa sozinho quando sair uma CVE nova para algo que você usa.</div>

</div>
</div>

<div v-click class="tip">

**Por que importa:** no Log4Shell, quem tinha SBOM respondeu "onde usamos log4j?" com uma busca. Quem não tinha, foi caçar sistema por sistema.

</div>

<!--
SBOM = Software Bill of Materials. Analogia: rótulo de ingredientes de um alimento, ou a lista de peças de um carro que permite fazer recall.

Formatos: CycloneDX (da própria OWASP) e SPDX (Linux Foundation, norma ISO). Não é coisa só de Java: npm sbom no Node, cyclonedx-py no Python, Syft e Trivy para imagens Docker. Governos já exigem de fornecedores (EUA, Ordem Executiva 14028; UE, Cyber Resilience Act).

TODO: rodar o exemplo num projeto Spring Boot de verdade para validar os comandos e a saída antes da apresentação.
-->
