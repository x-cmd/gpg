---
x-title: "Como o x-cmd/gpg protege nossos usuários — e como usá-lo"
x-desc: "Como o keyring GPG da equipe x-cmd protege os usuários finais contra ataques à cadeia de suprimentos, e como usar essas chaves na prática — instalar um pacote assinado, verificar uma release, conferir um fingerprint com uma referência independente."
x-sidebar: "Como o x-cmd/gpg protege nossos usuários"
x-keywords: "gpg, o que é gpg, tutorial de gpg, chave pública, chave privada, chave gpg, assinatura gpg, gpg verify, gpg import, x gpg, usuário final, cadeia de suprimentos, âncora de confiança"
x-json-ld:
  '@context': https://schema.org
  '@graph':
    - '@type': TechArticle
      headline: "Como o x-cmd/gpg protege nossos usuários — e como usá-lo"
      inLanguage: 'pt-BR'
      about: "Como o x-cmd/gpg protege os usuários finais e como eles usam o keyring"
---

# Como o x-cmd/gpg protege nossos usuários — e como você o usa

O trabalho da equipe x-cmd ao disponibilizar este repositório do chaveiro é garantir que, quando você instalar o x-cmd na sua máquina, tenha uma prova criptográfica de que os bytes vieram de nós, e não de um impostor. Este artigo mostra *como protegemos você* (qual é o modelo de confiança e quais são os compromissos da equipe) e *como você o usa na prática* (instalar um pacote assinado, verificar um release, fixar uma impressão digital (fingerprint) com base em uma referência independente).

O artigo pressupõe Linux/macOS com o `gpg` (ou `gpg2`) instalado. A maioria das distribuições já o inclui por padrão; se a sua não incluir, use `dnf install gnupg2` / `apt install gnupg2`.

## Como protegemos você

O modelo de confiança é propositalmente pequeno e explícito. Três coisas juntas tornam o sistema seguro:

1. **O repositório é a fonte canônica.** Este repositório é o único lugar em que a equipe mantém o chaveiro. Não operamos um keyserver separado nem distribuímos por CDNs. Todo byte das chaves públicas vem deste repositório.
2. **Os consumidores baixam via HTTPS de um domínio que controlamos.** `https://raw.githubusercontent.com/x-cmd/gpg/...` e `https://x-cmd.com/gpg/...` são os dois únicos canais endossados pela equipe. Ambos apontam para os mesmos bytes — o primeiro é a fonte, o segundo é uma camada de apresentação gerada no momento do deploy a partir deste repositório.
3. **Os consumidores fixam a impressão digital com base em uma referência independente.** Importar uma chave não basta — os bytes podem estar errados. A impressão digital precisa bater com uma fonte *independente* (seu próprio conhecimento obtido por outro canal, uma referência no `index.tsv`, o site da equipe). A comparação em três vias — chaveiro local vs `index.tsv` vs site da equipe — é o passo que sustenta tudo.

Como os compromissos da equipe funcionam na prática:

- **Somente a equipe pode alterar `keyring/` ou `index.tsv`.** Pull requests externos são fechados sem merge. Isso é um princípio de cadeia de suprimentos, não uma questão de cortesia — um PR que troca uma impressão digital real por uma parecida é um ataque, não uma contribuição.
- **A rotação de chaves é responsabilidade da equipe.** Quando uma chave expira ou é rotacionada, a equipe publica a nova chave neste repositório e atualiza o `index.tsv`. A chave antiga continua disponível em `keyring/archive/`, para que verificações históricas continuem passando.
- **Documentado em linguagem simples, sem marketing.** A documentação explica o que fazemos e por quê. Se você encontrar uma lacuna ou algo que possamos fazer melhor, abra uma issue — agradecemos o feedback.

O que *não* fazemos:

- **Não enviamos chaves para keys.openpgpg.org nem keyserver.ubuntu.com.** As chaves são distribuídas por este repositório. Se você encontrar nossa chave em um keyserver público, alguém que não somos nós a colocou lá.
- **Não autorizamos nenhum mirror ou proxy CDN de terceiros.** Baixe diretamente de `raw.githubusercontent.com` ou `x-cmd.com`. Veja no rodapé do LICENSE a cláusula sobre redistribuição por proxy.
- **Não opinamos sobre se você deve manter chaves antigas no seu host.** Essa é uma decisão do usuário; veja a filosofia em [5. Sigstore, Cosign e assinatura dupla](./5-sigstore-cosign-and-double-signing.en.md).

## O que é GPG, em poucas palavras

O **GPG** (GNU Privacy Guard) é um programa de criptografia de código aberto que implementa o padrão **OpenPGP**. Ele executa as operações criptográficas: criptografar, descriptografar, gerar assinaturas e verificar assinaturas. Ele é o programa.

Uma **chave GPG** é a credencial de dados sobre a qual o programa opera — um par de chaves composto por uma **chave pública** (pode ser compartilhada com segurança) e uma **chave privada** (deve ser mantida em segredo). A chave pública verifica as assinaturas feitas pela chave privada correspondente; a chave privada é a que assina.

Se você for guardar uma única coisa deste artigo, que seja esta: **a impressão digital é a identidade criptográfica de uma chave**. É a string hexadecimal de 40 caracteres (por exemplo, `4E1C1B9E5C5F0A2D7B3C...`) que aparece quando você executa `gpg --list-keys --fingerprint`. Duas chaves com a mesma impressão digital são, por definição, a mesma chave — não existe outra fonte de identidade. Se você fixar a impressão digital certa, terá fixado a chave certa.

## Cenários comuns do usuário final

### Cenário 1: instalar um pacote assinado

A maioria dos gerenciadores de pacotes do Linux (`dnf`, `apt`, `zypper`, `pacman`) verifica assinaturas GPG automaticamente. O fluxo típico:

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

Se você pular a importação, o gerenciador de pacotes se recusa a instalar ou exibe um aviso sobre assinatura não confiável. Isso é intencional — pacotes não assinados são um risco para a cadeia de suprimentos.

### Cenário 2: verificar manualmente um artefato baixado

Para tarballs, releases de código-fonte ou qualquer artefato que não seja gerenciado por um gerenciador de pacotes, verifique manualmente:

```sh
# Pull the team's keyring and import it
curl -fsSL https://raw.githubusercontent.com/x-cmd/gpg/main/keyring/keyring.asc \
  | gpg --import

# Verify the signature
gpg --verify x-cmd-1.2.3.tar.gz.asc x-cmd-1.2.3.tar.gz

# Output should end with "Good signature from ..."
```

Se a saída disser `BAD signature`, **pare e investigue antes de confiar no arquivo**. Os bytes não correspondem ao que a equipe assinou.

### Cenário 3: confirmar que a impressão digital bate com uma referência independente

Importar uma chave não basta — você também precisa confirmar que a impressão digital bate com o que diz uma fonte independente. O repositório x-cmd publica a impressão digital da equipe no [`index.tsv`](../index.tsv); faça a conferência cruzada após importar:

```sh
# After `gpg --import`, list the fingerprint
gpg --list-keys --with-colons x-cmd \
  | awk -F: '/^fpr:/{print $10}'
# Compare to the fingerprint in index.tsv
curl -fsSL https://raw.githubusercontent.com/x-cmd/gpg/main/index.tsv \
  | awk -F'\t' 'NR > 1 {print $3}'
```

Se baterem, os bytes que você obteve são os bytes que a equipe publicou. Se não baterem, **pare** — você pode ter baixado de uma fonte diferente da que imaginava.

### Cenário 4: usar o módulo shell `x gpg`

Se você tem o `x` (o framework shell do x-cmd) instalado, o módulo `x gpg` encapsula o fluxo manual, com cache e conferência cruzada da impressão digital:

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

O `x gpg` fica em `mod/gpg/`, no `x-cmd/x-cmd` — é pequeno o bastante para ser auditado de ponta a ponta, caso você queira verificar a própria ferramenta.

## Três formas de obter o chaveiro

Há três caminhos oficiais para obter os bytes do chaveiro da equipe. Todos servem os mesmos bytes.

**Caminho 1 — curl direto do GitHub.** O mais rápido, sem dependências, funciona em qualquer lugar.

```sh
curl -fsSL https://raw.githubusercontent.com/x-cmd/gpg/main/keyring/keyring.asc \
  | gpg --import
```

**Caminho 2 — módulo shell `x gpg`.** Adiciona cache e conferência cruzada da impressão digital.

```sh
x gpg import
```

**Caminho 3 — `https://x-cmd.com/gpg/`.** Uma camada de apresentação com URL curta, gerada no momento do deploy a partir deste repositório do GitHub. É conveniente para URLs curtas como `rpm --import https://x-cmd.com`.

```sh
sudo rpm --import https://x-cmd.com
```

**Não** passe por nenhuma CDN, proxy reverso ou serviço de cache de terceiros (jsdelivr, gcore, statically etc.). Um proxy pode retornar bytes de alguns minutos atrás — inclusive bytes anteriores a uma rotação de chave — e sua verificação de impressão digital ainda passará com esses bytes desatualizados. Veja no rodapé do LICENSE a justificativa da âncora de confiança.

## Armadilhas comuns

### "Public key not found" durante a instalação

O banco de dados rpm do seu sistema não tem a chave pública da equipe. Importe-a (Cenário 1 acima).

### O cache da CDN

A forma mais comum de importar uma chave desatualizada sem saber. Baixe sempre diretamente do GitHub, sem intermediários.

### A chave parecida

Um atacante cria uma chave com um UID igual ao da equipe (mesmo nome, mesmo e-mail), mas com outra impressão digital. Você executa `gpg --search-keys <email>` em um keyserver público, vê um UID que bate e importa — sem conferir a impressão digital. **Nunca pesquise em keyservers a chave de uma equipe conhecida.** Baixe diretamente deste repositório. Fixe a impressão digital.

### A reutilização do handle

Depois de uma rotação, a nova chave assume o mesmo handle. Suas ferramentas fixam "a chave oficial" — mas a sequência de bytes mudou. **Sempre fixe a impressão digital, não o handle.**

### O ID curto de chave

Algumas receitas fixam o ID curto de chave de 32 bits (`0xDEADBEEF`). Truncar 160 bits para 32 bits é reversível na prática — um atacante pode criar uma chave cujo ID curto truncado coincida com o de um alvo. Não use o ID curto para fixar chaves. **Sempre use a impressão digital completa de 40 caracteres.**

## Confiança no primeiro uso

Se você não consegue acessar uma referência independente como fonte da verdade (por exemplo, não consegue acessar `x-cmd.com` nem comparar com o `index.tsv`), resta apenas "confiar nos bytes que o GitHub serve". Para a maioria dos casos de uso de consumidores, isso é suficiente — o certificado do GitHub vincula `https://your.tld` à autoridade certificadora do GitHub, que está no repositório de certificados confiáveis do seu sistema operacional.

Se o seu modelo de ameaças inclui "o GitHub serve os bytes errados", você precisa de verificação por outro canal — normalmente, uma mensagem assinada enviada pelos outros canais da equipe confirmando a nova impressão digital. A equipe publica essas mensagens nas transições.

## Onde ler a seguir

- [3. Estratégia de chave anual](./3-annual-key-strategy-explained.en.md) — a estratégia de longo prazo da equipe para rotação de chaves GPG (chave mestra da comunidade + chave anual de isolamento).
- [4. Convenções de nomenclatura de UID GPG](./4-gpg-uid-naming-conventions.en.md) — ™/® no UID, impressão digital como âncora.
- [5. Sigstore, Cosign e assinatura dupla](./5-sigstore-cosign-and-double-signing.en.md) — a alternativa moderna para cadeias de suprimentos cloud-native e os argumentos a favor de assinar com os dois.
