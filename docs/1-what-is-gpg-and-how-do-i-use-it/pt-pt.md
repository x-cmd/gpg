---
x-title: "Como o x-cmd/gpg protege os nossos utilizadores — e como o usar"
x-desc: "Como o keyring GPG da equipa x-cmd protege os utilizadores finais de ataques à cadeia de fornecimento, e como usar efetivamente essas chaves — instalar um pacote assinado, verificar um lançamento, confirmar uma impressão digital com base numa referência independente."
x-sidebar: "Como o x-cmd/gpg protege os nossos utilizadores"
x-keywords: "gpg, o que é o gpg, tutorial de gpg, chave pública, chave privada, chave gpg, assinatura gpg, verificação gpg, importação gpg, x gpg, utilizador final, cadeia de fornecimento, âncora de confiança"
x-json-ld:
  '@context': https://schema.org
  '@graph':
    - '@type': TechArticle
      headline: "Como o x-cmd/gpg protege os nossos utilizadores — e como o usar"
      inLanguage: 'pt-PT'
      about: "Como o x-cmd/gpg protege os utilizadores finais e como estes usam o keyring"
---

# Como o x-cmd/gpg protege os nossos utilizadores — e como o usar

A tarefa da equipa x-cmd ao disponibilizar este repositório de porta-chaves é garantir que, quando instala o x-cmd na sua máquina, tem uma prova criptográfica de que os bytes vieram de nós e não de um impostor. Este artigo explica *como o protegemos* (qual é o modelo de confiança, quais são os compromissos da equipa) e *como o usar na prática* (instalar um pacote assinado, verificar um lançamento, fixar uma impressão digital (fingerprint) contra uma referência independente).

O artigo pressupõe Linux/macOS com o `gpg` (ou `gpg2`) instalado. A maioria das distribuições inclui-o por predefinição; se a sua não o incluir, `dnf install gnupg2` / `apt install gnupg2`.

## Como o protegemos

O modelo de confiança é deliberadamente pequeno e explícito. Três elementos, em conjunto, tornam o sistema seguro:

1. **O repositório é a fonte canónica.** Este repositório é o único local onde a equipa mantém o porta-chaves. Não gerimos um servidor de chaves separado nem distribuímos através de CDNs. Cada byte das chaves públicas vem deste repositório.
2. **Os consumidores obtêm as chaves por HTTPS a partir de um domínio que controlamos.** `https://raw.githubusercontent.com/x-cmd/gpg/...` e `https://x-cmd.com/gpg/...` são os únicos dois canais que a equipa aprova. Ambos apontam para os mesmos bytes — o primeiro é a fonte, o segundo é uma camada de apresentação construída a partir deste repositório no momento da publicação.
3. **Os consumidores fixam a impressão digital contra uma referência independente.** Importar uma chave não é suficiente — os bytes podem estar errados. A impressão digital tem de coincidir com uma fonte *independente* (o seu próprio conhecimento obtido por outro canal, uma referência no `index.tsv`, o site da equipa). A comparação a três — porta-chaves local vs `index.tsv` vs site da equipa — é o passo determinante.

Como se traduzem na prática os compromissos da equipa:

- **Só a equipa pode alterar `keyring/` ou `index.tsv`.** Os pull requests externos são fechados sem merge. É um princípio de cadeia de fornecimento, não uma questão de cortesia — um PR que troque uma impressão digital verdadeira por outra parecida é um ataque, não uma contribuição.
- **A rotação de chaves é responsabilidade da equipa.** Quando uma chave expira ou é rodada, a equipa publica a nova chave neste repositório e atualiza o `index.tsv`. A chave antiga continua disponível em `keyring/archive/`, para que as verificações históricas continuem a passar.
- **Documentado em linguagem simples, sem marketing.** A documentação explica o que fazemos e porquê. Se encontrar uma lacuna ou algo que possamos fazer melhor, abra uma issue — agradecemos o feedback.

O que *não* fazemos:

- **Não enviamos chaves para keys.openpgpg.org nem para keyserver.ubuntu.com.** As chaves são distribuídas através deste repositório. Se encontrar a nossa chave num servidor de chaves público, foi outra pessoa que a colocou lá.
- **Não autorizamos qualquer espelho ou proxy CDN de terceiros.** Obtenha diretamente de `raw.githubusercontent.com` ou `x-cmd.com`. Consulte o rodapé da LICENSE para a cláusula de redistribuição por proxy.
- **Não tomamos posição sobre se deve manter chaves antigas no seu sistema.** Essa decisão cabe ao utilizador; consulte [5. Sigstore, Cosign e dupla assinatura](./5-sigstore-cosign-and-double-signing.en.md) para conhecer a filosofia.

## O que é o GPG, em poucas palavras

O **GPG** (GNU Privacy Guard) é um programa de cifragem de código aberto que implementa a norma **OpenPGP**. Executa as operações criptográficas: cifrar, decifrar, gerar assinaturas e verificar assinaturas. É o programa.

Uma **chave GPG** é a credencial, sob a forma de dados, com que o programa opera — um par de chaves composto por uma **chave pública** (pode ser partilhada sem risco) e uma **chave privada** (tem de ser mantida em segredo). A chave pública verifica as assinaturas feitas com a chave privada correspondente; é a chave privada que assina.

Se só se lembrar de uma coisa deste artigo, que seja esta: **a impressão digital é a identidade criptográfica de uma chave**. É a cadeia hexadecimal de 40 caracteres (p. ex., `4E1C1B9E5C5F0A2D7B3C...`) que vê ao executar `gpg --list-keys --fingerprint`. Duas chaves com a mesma impressão digital são, por definição, a mesma chave — não existe outra fonte de identidade. Se fixar a impressão digital certa, fixou a chave certa.

## Cenários comuns para o utilizador final

### Cenário 1: instalar um pacote assinado

A maioria dos gestores de pacotes Linux (`dnf`, `apt`, `zypper`, `pacman`) verifica as assinaturas GPG automaticamente. O fluxo típico é:

```sh
# RHEL / Fedora / Rocky: import the team's signing key, then install
sudo rpm --import https://raw.githubusercontent.com/x-cmd/gpg/main/keyring/keyring.asc
sudo dnf install x-cmd

# Debian / Ubuntu: import the team's signing key, then install
curl -fsSL https://raw.githubusercontent.com/x-cmd/gpg/main/keyring/keyring.asc \
  | sudo gpg --dearmor \
  | sudo tee /etc/apt/keyrings/x-cmd.gpg > /dev/null
sudo apt update && sudo apt install x-cmd
```

Se saltar a importação, o gestor de pacotes recusa a instalação ou apresenta um aviso sobre uma assinatura não fidedigna. É intencional — pacotes não assinados são um risco para a cadeia de fornecimento.

### Cenário 2: verificar manualmente um artefacto transferido

Para tarballs, lançamentos de código-fonte ou qualquer artefacto que não seja gerido por um gestor de pacotes, verifique manualmente:

```sh
# Pull the team's keyring and import it
curl -fsSL https://raw.githubusercontent.com/x-cmd/gpg/main/keyring/keyring.asc \
  | gpg --import

# Verify the signature
gpg --verify x-cmd-1.2.3.tar.gz.asc x-cmd-1.2.3.tar.gz

# Output should end with "Good signature from ..."
```

Se a saída indicar `BAD signature`, **pare e investigue antes de confiar no ficheiro**. Os bytes não correspondem ao que a equipa assinou.

### Cenário 3: confirmar que a impressão digital coincide com uma referência independente

Importar uma chave não é suficiente — também precisa de confirmar que a impressão digital coincide com o que indica uma fonte independente. O repositório do x-cmd publica a impressão digital da equipa no [`index.tsv`](../index.tsv); compare após a importação:

```sh
# After `gpg --import`, list the fingerprint
gpg --list-keys --with-colons x-cmd \
  | awk -F: '/^fpr:/{print $10}'
# Compare to the fingerprint in index.tsv
curl -fsSL https://raw.githubusercontent.com/x-cmd/gpg/main/index.tsv \
  | awk -F'\t' 'NR > 1 {print $3}'
```

Se coincidirem, os bytes que obteve são os que a equipa publicou. Se não coincidirem, **pare** — pode ter transferido de uma fonte diferente da que pensava.

### Cenário 4: usar o módulo de shell `x gpg`

Se tiver o `x` (a framework de shell x-cmd) instalado, o módulo `x gpg` envolve o fluxo manual com cache e verificação cruzada da impressão digital:

```sh
# One-shot import of the full keyring (with caching)
x gpg import

# Look up a specific key without importing
x gpg info official

# Verify a signature
x gpg verify x-cmd-1.2.3.tar.gz.asc x-cmd-1.2.3.tar.gz

# List keys already in your local keyring
x gpg ls
```

O `x gpg` está em `mod/gpg/` de `x-cmd/x-cmd` — suficientemente pequeno para ser auditado de ponta a ponta, caso queira verificar a própria ferramenta.

## Três formas de obter o porta-chaves

Há três vias oficiais para obter os bytes do porta-chaves da equipa. Todas servem os mesmos bytes.

**Via 1 — curl direto do GitHub.** A mais rápida, sem dependências, funciona em qualquer lado.

```sh
curl -fsSL https://raw.githubusercontent.com/x-cmd/gpg/main/keyring/keyring.asc \
  | gpg --import
```

**Via 2 — módulo de shell `x gpg`.** Acrescenta cache e verificação cruzada da impressão digital.

```sh
x gpg import
```

**Via 3 — `https://x-cmd.com/gpg/`.** Uma camada de apresentação com URL curto, construída a partir deste repositório GitHub no momento da publicação. Prática para URL curtos como `rpm --import https://x-cmd.com`.

```sh
sudo rpm --import https://x-cmd.com
```

**Não** encaminhe o pedido através de qualquer CDN de terceiros, proxy inverso ou serviço de cache (jsdelivr, gcore, statically, etc.). Um proxy pode devolver bytes de há alguns minutos — incluindo bytes anteriores a uma rotação de chaves — e a sua verificação da impressão digital continuará a passar com esses bytes desatualizados. Consulte o rodapé da LICENSE para a justificação da âncora de confiança.

## Erros comuns

### "Public key not found" durante a instalação

A base de dados rpm do seu sistema não tem a chave pública da equipa. Importe-a (Cenário 1, acima).

### A cache da CDN

A forma mais comum de importar uma chave desatualizada sem o saber. Obtenha sempre diretamente do GitHub, sem intermediários.

### A chave sósia

Um atacante cria uma chave com um UID igual ao da equipa (mesmo nome, mesmo email), mas com uma impressão digital diferente. Executa `gpg --search-keys <email>` num servidor de chaves público, vê um UID que coincide e importa — sem verificar a impressão digital. **Nunca procure em servidores de chaves a chave de uma equipa conhecida.** Obtenha-a diretamente deste repositório. Fixe a impressão digital.

### A reutilização do handle

Após uma rotação, a nova chave assume o mesmo handle. As suas ferramentas fixam "a chave oficial" — mas a sequência de bytes mudou. **Fixe sempre a impressão digital, não o handle.**

### O ID de chave curto

Algumas receitas fixam o ID de chave curto de 32 bits (`0xDEADBEEF`). Truncar 160 bits para 32 bits é, na prática, reversível — um atacante consegue criar uma chave cujo ID curto truncado coincida com o de um alvo. Não use o ID de chave curto para fixar. **Use sempre a impressão digital completa de 40 caracteres.**

## Confiar na primeira utilização

Se não conseguir aceder a uma referência independente que sirva de fonte de verdade (p. ex., não consegue aceder a `x-cmd.com` nem comparar com o `index.tsv`), fica limitado a "confiar nos bytes que o GitHub serve". Para a maioria dos casos de utilização, isso é suficiente — o certificado do GitHub fixa `https://your.tld` à autoridade de certificação do GitHub, que está no repositório de confiança do seu sistema operativo.

Se o seu modelo de ameaças incluir "o GitHub serve os bytes errados", precisa de verificação por outro canal — normalmente, uma mensagem assinada, enviada pelos outros canais da equipa, a confirmar uma nova impressão digital. A equipa publica essas mensagens nas transições.

## O que ler a seguir

- [3. Estratégia de chaves anuais](./3-annual-key-strategy-explained.en.md) — a estratégia de longo prazo da equipa para a rotação de chaves GPG (chave mestra comunitária + chave anual de isolamento).
- [4. Convenções de nomenclatura de UID GPG](./4-gpg-uid-naming-conventions.en.md) — ™/® no UID, a impressão digital como âncora.
- [5. Sigstore, Cosign e dupla assinatura](./5-sigstore-cosign-and-double-signing.en.md) — a alternativa moderna para cadeias de fornecimento cloud-native e os argumentos a favor da assinatura dupla.
