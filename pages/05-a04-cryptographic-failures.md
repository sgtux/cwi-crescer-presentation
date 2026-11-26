<div class="eyebrow">A04 · FALHAS CRIPTOGRÁFICAS · DESCEU DE #2 PARA #4</div>

# A ideia é antiga: Cifra de César

Criptografia estuda como se comunicar com segurança na presença de terceiros. Uma das cifras mais antigas troca cada letra pela que está N posições à frente.

<div class="grid grid-cols-3 gap-6 mt-6 items-center">
  <img src="/img/a04-julio-cesar.webp" alt="Busto de Júlio César" class="fig h-44" />
  <img src="/img/a04-cifra-cesar.webp" alt="Disco da Cifra de César" class="fig h-44" />
  <div class="flex flex-col gap-2 text-sm">
    <div class="item"><span class="code">Mensagem</span> CIFRA</div>
    <div class="item"><span class="code">Chave</span> 2</div>
    <div class="item"><span class="code">Cifrado</span> EKHTC</div>
  </div>
</div>

<div class="tip">Quem tem a chave desfaz o processo. A matemática mudou muito desde então; a ideia de uma chave secreta, não.</div>

---

<div class="eyebrow">A04 · FALHAS CRIPTOGRÁFICAS · DESCEU DE #2 PARA #4</div>

# Codificar, cifrar e resumir não são a mesma coisa

<div class="grid grid-cols-3 gap-4 mt-8">
  <div v-click class="step"><b>Encode</b><br>Só muda o formato. Qualquer um desfaz, sem segredo.<br><br><code>base64</code>, <code>base32</code>, URL encode<br><br><b>Não protege nada.</b></div>
  <div v-click class="step"><b>Criptografia</b><br>Embaralha com uma <b>chave</b>. Só quem tem a chave desfaz.<br><br><code>AES</code>, <code>RSA</code><br><br><b>Reversível</b> para quem tem o segredo.</div>
  <div v-click class="step"><b>Hash</b><br>Gera um resumo de <b>tamanho fixo</b>. Não tem volta: só dá para comparar.<br><br><code>SHA-256</code>, <code>bcrypt</code><br><br><b>Irreversível.</b> Ideal para senhas.</div>
</div>

```bash
echo "Esta é uma mensagem SECRETA!!!" | base64     # RXN0YSDDqSB1bWEgbWVuc2Fn...
echo "RXN0YSDDqSB1bWEgbWVuc2Fn..."   | base64 -d  # e o "segredo" volta
```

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

<div class="eyebrow">A04 · EXEMPLO REAL</div>

# Proton Mail: nem a empresa consegue ler

<img src="/img/a04-proton-mail.webp" alt="Explicação da criptografia de acesso zero do Proton Mail" class="fig h-36 mt-6" />

<div class="grid grid-cols-2 gap-8 mt-6 text-sm">
<div class="step">Os e-mails ficam guardados cifrados com a <b>chave pública</b> do dono da caixa. Só a <b>chave privada</b> dele abre.</div>
<div class="step">Resultado: mesmo com uma ordem judicial ou um vazamento do servidor, o conteúdo continua ilegível.</div>
</div>

---

<div class="eyebrow">A04 · HASH DE SENHA</div>

# Como hashes de senha são quebrados

<div class="grid grid-cols-2 gap-8 mt-4">
<div>
<div class="flex flex-col gap-3 text-sm">
  <div v-click class="item"><span class="code">Força bruta</span> Uma GPU testa bilhões de MD5 ou SHA-1 por segundo.</div>
  <div v-click class="item"><span class="code">Rainbow table</span> Tabelas prontas de hash → senha. Basta procurar.</div>
  <div v-click class="item"><span class="code">Colisão</span> Duas entradas diferentes com o mesmo hash. Já é prática no MD5 e no SHA-1.</div>
  <div v-click class="item"><span class="code">Salt</span> Um valor aleatório somado à senha antes do hash. A mesma senha gera hashes diferentes e as tabelas prontas param de funcionar.</div>
</div>
</div>
<div>

| Senha | MD5 |
|---|---|
| 123456 | `e10adc3949ba59ab…` |
| password | `5f4dcc3b5aa765d6…` |
| iloveyou | `f25a2fc72690b780…` |
| iloveyou + salt | `38d72b8e1c8fb24e…` |

</div>
</div>

<!--
Mostre ao vivo: cole e10adc3949ba59abbe56e057f20f883e num buscador ou site de rainbow table e veja "123456" aparecer na hora.
-->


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

<div class="eyebrow">A04 · QUEBRA NA PRÁTICA</div>

# Força bruta e tabelas prontas

<div class="grid grid-cols-2 gap-8 mt-6 items-start">
<div>
  <img src="/img/a04-hashcat.webp" alt="Benchmark do hashcat com SHA1 numa RTX 2080 Ti" class="fig h-44" />
  <div class="cap"><b>hashcat</b> numa GeForce RTX 2080 Ti: cerca de <b>14,7 bilhões</b> de SHA-1 por segundo.</div>
</div>
<div>
  <img src="/img/a04-rainbow-online.webp" alt="Tabela de especificação de rainbow tables disponíveis" class="fig h-44" />
  <div class="cap"><b>Rainbow tables</b> prontas para MD5, SHA-1 e NTLM estão disponíveis para download.</div>
</div>
</div>

<div class="tip">Por isso hash rápido não serve para senha: o algoritmo certo é lento de propósito e usa salt.</div>

---

<div class="eyebrow">A04 · QUAL ALGORITMO USAR</div>

# Para senhas, use um hash feito para senhas

| Algoritmo | ✅ Prós | ❌ Contras | No Spring |
|---|---|---|---|
| **Argon2id** | Mais resistente a GPU/ASIC, 3 parâmetros ajustáveis | Mais complexo, consome mais memória | `Argon2PasswordEncoder` |
| **bcrypt** | Simples, 20+ anos de uso, suporte universal | Pouca memória (mais fraco contra GPU) | `BCryptPasswordEncoder` |
| **scrypt** | Usa muita memória, bom meio-termo | Implementações e configuração variam | `SCryptPasswordEncoder` |

<div class="tip">

**Nunca:** MD5, SHA-1 ou SHA-256 puro. Eles são rápidos de propósito, e para senha rápido é ruim. Comece com `PasswordEncoderFactories.createDelegatingPasswordEncoder()`, que permite trocar o algoritmo depois sem quebrar as senhas antigas.

</div>

---
layout: two-cols-header
---

<div class="eyebrow">A04 · FALHAS CRIPTOGRÁFICAS · DESCEU DE #2 PARA #4</div>

# Cryptographic Failures

Dados sensíveis protegidos com algoritmo fraco — ou sem proteção nenhuma.

::left::

### ❌ Vulnerável

```java
MessageDigest md =
    MessageDigest.getInstance("MD5");
byte[] hash =
    md.digest(senha.getBytes());
// MD5 é rápido e sem salt
```

::right::

### ✅ Seguro

```java
PasswordEncoder enc =
    new BCryptPasswordEncoder();
String hash = enc.encode(senha);
// salt automático, lento de propósito
boolean ok = enc.matches(digitada, hash);
```

<div class="tip col-span-2">

**Na prática:** para tokens use `SecureRandom` (nunca `Random` ou `Math.random`), HTTPS sempre, e nenhuma chave secreta no código ou no Git.

</div>

<!--
Explique por que “lento” é bom: quem vaza o banco precisa testar bilhões de senhas. Hash não é criptografia: não dá para “descriptografar”, só comparar.
-->
