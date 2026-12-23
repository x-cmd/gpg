---
x-title: "Sigstore, Cosign e assinatura dupla"
x-desc: "Um único artigo abrangente sobre o Sigstore — o que é o Sigstore, o que é o Cosign, como Fulcio e Rekor se encaixam; cenários de usuário final para verificar artefatos assinados com Sigstore; comparação com o GPG; a distinção da confiança pré-institucional; a estratégia de assinatura dupla e quando ela vale a pena. **Independente de projeto; exploratório.**"
x-sidebar: "Sigstore, Cosign e assinatura dupla"
x-keywords: "sigstore, cosign, fulcio, rekor, log de transparência, assinatura sem chave, oci, container, slsa, cadeia de suprimentos, gpg vs sigstore, assinatura dupla, dual signing, cncf, cosign verify, usuário final"
x-json-ld:
  '@context': https://schema.org
  '@graph':
    - '@type': TechArticle
      headline: "Sigstore, Cosign e assinatura dupla"
      inLanguage: 'pt-BR'
      about: "Ecossistema Sigstore / Cosign, comparação com GPG e assinatura dupla"
---

# Sigstore, Cosign e assinatura dupla

Dois paradigmas distintos de assinatura dominam a segurança da cadeia de suprimentos de software em 2026. O **GPG** é o padrão de fato para assinar software desde os anos 1990; o **Sigstore** é um ecossistema mais recente (2021+), centrado em assinatura *keyless* apoiada por um provedor de identidade OIDC e um log de transparência público. Este é o artigo unificado sobre Sigstore — um passeio pelo ecossistema (Cosign / Fulcio / Rekor), cenários de verificação pelo usuário final, comparação com o GPG, a distinção da confiança pré-institucional e a estratégia de assinatura dupla.

> **Status: exploratório.** Até o momento em que este texto foi escrito, a equipe do x-cmd não adotou nenhuma das duas abordagens para assinar releases de fato.

## Cenários de usuário final: verificando artefatos assinados com Sigstore

Se você é um usuário final verificando um artefato assinado com Sigstore (uma imagem de contêiner OCI, um blob acompanhado da saída do `cosign sign-blob` etc.), o fluxo típico é:

### Cenário A: verificar uma imagem de contêiner

```sh
# Install cosign (https://docs.sigstore.dev/cosign/installation/)
# Then:
cosign verify --keyless \
  ghcr.io/example/app:v1.2.3 \
  --certificate-identity-regexp '^https://github.com/example/.*$' \
  --certificate-oidc-issuer 'https://token.actions.githubusercontent.com'
```

Isso confere se:

1. A assinatura foi produzida por um certificado emitido pelo Fulcio com o emissor OIDC esperado (aqui, o GitHub Actions).
2. A identidade do certificado corresponde ao padrão esperado (aqui, qualquer coisa sob `github.com/example/`).
3. A assinatura está registrada no Rekor com uma prova de inclusão válida.
4. O digest da imagem corresponde ao digest assinado.

A saída esperada termina com `Verified OK`. Qualquer outra coisa — `FAILED to verify`, uma identidade OIDC inesperada — significa parar e investigar.

### Cenário B: verificar um blob com sig + cert + bundle separados

Para artefatos que não são imagens de contêiner (um RPM, um tarball de release, um binário), o publicador normalmente distribui a assinatura como três arquivos separados junto ao artefato:

```text
package.rpm        ← the artifact
package.rpm.sig    ← the signature (binary or base64)
package.rpm.cert   ← the Fulcio certificate
package.rpm.bundle ← the Rekor inclusion proof
```

Verificação:

```sh
cosign verify-blob \
  --signature package.rpm.sig \
  --certificate package.rpm.cert \
  --bundle package.rpm.bundle \
  --certificate-identity your-identity \
  --certificate-oidc-issuer https://your-idp/ \
  package.rpm
```

A saída esperada termina com `Verified OK`.

### Cenário C: conferir a identidade OIDC

A identidade OIDC é a coisa mais importante a verificar — é o equivalente criptográfico da "assinatura" do publicador no Sigstore. Uma identidade de assinatura típica de CI:

```text
https://github.com/example/app/.github/workflows/release.yml@refs/tags/v1.2.3
```

O publicador informa o que você deve esperar; você fixa esse valor literalmente no `cosign verify`. Se o campo de identidade do certificado não corresponder, a assinatura foi produzida por outra coisa — possivelmente um atacante que, por acaso, tinha o controle da conta OIDC naquele momento.

### Armadilhas comuns (usuário final)

- **Regex de identidade OIDC errada.** Um padrão frouxo demais (`.*example.*`) aceita mais do que você pretendia. Fixe especificamente o workflow / repositório em que você confia.
- **`--certificate-identity-regexp` desatualizado.** Se o publicador mudar o caminho do arquivo de workflow, a regex não vai corresponder. Atualize a cada novo release.
- **Bundle ausente.** Sem `--bundle`, o cosign recorre à busca no Rekor público, o que não é problema para usuários finais, mas é mais lento. Publicadores que distribuem artefatos para uso offline devem incluir a prova de inclusão no bundle.
- **Confundir Cosign com Docker Content Trust.** São ecossistemas diferentes; o `cosign verify` não verifica assinaturas do `DOCKER_CONTENT_TRUST`, e vice-versa.

## Resumo em um parágrafo

O **Sigstore** é um projeto (originalmente do Google, hoje um projeto graduado da CNCF sob a Linux Foundation) que oferece assinatura de software *keyless* — certificados de curta duração vinculados a identidades OIDC, registrados em um log público somente de acréscimo, com ferramentas de verificação. O **Cosign** é a ferramenta de CLI do Sigstore para assinar e verificar imagens de contêiner, blobs, atestações e artefatos semelhantes. O **Fulcio** é a autoridade certificadora que emite os certificados de assinatura de curta duração. O **Rekor** é o log de transparência que registra publicamente cada evento de assinatura. Juntos, eles permitem que uma equipe publique artefatos assinados *sem gerenciar nenhuma chave privada de longo prazo* — o preço disso é que a identidade de assinatura fica ancorada em um provedor de identidade OIDC (normalmente GitHub ou Google), e não em uma chave que a equipe detém.

## As três peças

![cosign](https://repo.x-cmd.io/cosign.svg)

### Cosign — a CLI

O Cosign é a ferramenta com que o usuário interage. Ele faz duas coisas: **assinar** (produz uma assinatura, um certificado e uma entrada no log de transparência) e **verificar** (confere se uma assinatura foi produzida por determinada identidade e está registrada no Rekor).

Comandos típicos:

```sh
# Sign a container image (most common use case)
cosign sign --keyless ghcr.io/example/app:v1.2.3

# Sign an arbitrary blob (e.g. an RPM)
cosign sign-blob --output-signature sig \
  --output-certificate cert \
  package.rpm

# Verify a container image
cosign verify --keyless ghcr.io/example/app:v1.2.3

# Verify a blob
cosign verify-blob --signature sig \
  --certificate cert \
  --certificate-identity github \
  --certificate-oidc-issuer https://github.com/login/oauth \
  package.rpm
```

`--keyless` é o padrão em 2026 — o sentido todo do Sigstore é que você não precisa de uma chave privada de longo prazo.

### Fulcio — a autoridade certificadora

O Fulcio é a CA que emite os certificados de assinatura de curta duração. Quando você executa `cosign sign --keyless`:

1. O Cosign pede ao seu provedor de identidade OIDC (normalmente o GitHub Actions ou `gh auth login`) um token de identidade OIDC — um JWT assinado que afirma "eu sou o usuário X na organização Y".
2. O Cosign envia esse token ao Fulcio.
3. O Fulcio verifica o token OIDC e então emite um certificado de assinatura X.509 que vincula a identidade OIDC (por exemplo, `https://github.com/example/.github/workflows/release.yml@refs/tags/v1.2.3`) a uma chave pública nova, gerada para este evento de assinatura.
4. O certificado expira em ~10 minutos (o Fulcio é configurado, por padrão, com certificados de vida curta).
5. O Cosign usa a chave privada correspondente para assinar o artefato e depois joga a chave privada fora.

O artefato assinado, a assinatura e o certificado são então enviados ao Rekor para registro de transparência.

### Rekor — o log de transparência

O Rekor é uma árvore de Merkle somente de acréscimo, encadeada por hashes, com todos os eventos de assinatura que a rede Sigstore já processou. Cada evento de assinatura do Cosign reúne a assinatura, o certificado e o hash do artefato e os submete como uma entrada do Rekor; o Rekor devolve uma prova de inclusão que liga a entrada à raiz de Merkle.

Consequências práticas:

- Todo evento de assinatura é **público** e **à prova de adulteração silenciosa**.
- O Rekor cresce para sempre; os nós completos mantêm a árvore inteira.
- O Rekor é operado pelo projeto Sigstore; os clientes se comunicam com uma instância pública em `rekor.sigstore.dev`, mas também podem rodar a própria.

### Ferramentas de apoio

Algumas outras ferramentas completam o ecossistema:

- **gitsign** — assina commits do Git usando o Sigstore (Cosign + Fulcio + Rekor) em vez do GPG. Um substituto direto para `git commit -S`.
- **integração com policy-controller / kyverno** — webhooks de admissão do Kubernetes que rejeitam toda imagem assinada com Cosign cuja assinatura não seja validada contra a identidade configurada.
- **SLSA provenance** — as ferramentas do Sigstore costumam assinar e verificar atestações de SLSA provenance (in-toto) junto com as assinaturas de artefatos.
- **integração com The Update Framework (TUF)** — metadados assinados do TUF podem ser assinados com o Cosign.

## Fluxo típico de assinatura e verificação

### Assinatura (lado do publicador)

```
1. CI build runs `cosign sign-blob package.rpm`
2. Cosign obtains an OIDC token from the IdP (e.g. GitHub
   Actions exposes `$ACTIONS_ID_TOKEN_REQUEST_TOKEN`)
3. Cosign sends the token to Fulcio
4. Fulcio returns a short-lived X.509 certificate bound to
   the OIDC identity
5. Cosign generates a fresh keypair, signs the artifact
   with the private half, throws the private half away
6. Cosign submits {signature, certificate, artifact-hash}
   to Rekor
7. Rekor returns an inclusion proof
8. Cosign writes the signature, certificate, and Rekor
   bundle alongside the artifact (or attaches them in the
   container registry, in the case of OCI images)
```

### Verificação (lado do consumidor)

```
1. Consumer pulls the artifact + signature + certificate +
   bundle
2. Consumer runs `cosign verify-blob` (or `cosign verify`
   for OCI)
3. Cosign checks the certificate chain: signed by Fulcio,
   within the ~10 minute validity window
4. Cosign checks the OIDC identity in the certificate:
   matches the expected identity
5. Cosign checks the Rekor inclusion proof: the signature
   was logged, and the bundle's Merkle root matches the
   signed checkpoint
6. Cosign verifies the artifact signature against the
   certificate's public key
```

Cada etapa pode ser conferida de forma independente.

## Sigstore vs GPG

| Dimensão                  | GPG (tradicional)                                              | Sigstore (keyless)                                                  |
| ---                       | ---                                                            | ---                                                                  |
| **Mecanismo central**     | Assina com uma chave privada de longo prazo; verifica com a chave pública correspondente. | Assina com um certificado de curta duração (~10 min) vinculado a uma identidade OIDC; verifica pela cadeia de certificados e pela entrada no log de transparência. |
| **Ônus das credenciais**  | Uma chave privada de longo prazo que precisa ser gerada, distribuída, rotacionada e protegida. Vazamento = risco de falsificação retroativa durante toda a vida útil da chave. | Sem chave de longo prazo. Um par de chaves novo é gerado a cada evento de assinatura, dentro do processo de assinatura; a metade privada é destruída logo em seguida. |
| **Raiz de confiança**     | A chave pública, entregue por um canal confiável (HTTPS a partir de um domínio controlado pela equipe), mais o que quer que o consumidor importe para o seu keyring. | O provedor de identidade OIDC (GitHub, Google etc.) que responde pela identidade de assinatura, mais o log de transparência do Sigstore (Rekor), que registra publicamente cada evento de assinatura. |
| **Auditoria / não repúdio** | Fraco: uma assinatura diz "esta chave assinou este artefato", mas não informa onde nem quando de forma pública e verificável. | Forte: cada assinatura é espelhada no Rekor com a identidade OIDC, o hash do artefato e um timestamp. Qualquer pessoa pode auditar quem assinou o quê, quando e a partir de qual identidade. |
| **Aderência ao ecossistema** | Nativo em RPM / DEB / Apt / Pacman. A verificação é embutida nos gerenciadores de pacotes do sistema operacional. | Nativo em imagens de contêiner OCI, admission controllers do Kubernetes, pacotes npm, atestações do GitHub Actions. Suporte limitado em gerenciadores de pacotes do sistema operacional em 2026. |
| **Revogação**             | Possível por meio do certificado de revogação OpenPGP, mas distribuir a própria revogação é um problema manual. | Implícita: os certificados têm vida curta por projeto; a revogação é automática (sem certificado novo = sem assinatura nova). |
| **Base da confiança**    | Peer-to-peer — qualquer um pode assinar, qualquer um pode fazer pinning; funciona para indivíduos e projetos pré-institucionais. | Institucional — ancorada em um provedor de identidade OIDC (GitHub, Google, …); exige ser uma entidade conhecida. |

### Análise da raiz de confiança

**A cadeia de confiança do GPG** passa por três camadas:

1. A matemática: a validade da assinatura (sempre verdadeira se o par de chaves não tiver sido adulterado).
2. A chave: os *bytes específicos* da chave pública que o consumidor importa. O fingerprint é um compromisso de 160 bits; se você tem os bytes certos, está criptograficamente preso a quem os produziu.
3. O canal: como o consumidor obteve esses bytes. É aí que está a confiança de fato — `https://x-cmd.com/gpg/`, tarballs de release assinados, um curl a partir de um USB verificado. Defesa: confiar no canal
+ fazer pinning do fingerprint.

**A cadeia de confiança do Sigstore** passa por:

1. A matemática: a validade da assinatura em relação ao certificado de curta duração.
2. O certificado: um cert x.509 emitido pelo Fulcio que vincula uma identidade OIDC a uma chave pública gerada para este único evento de assinatura.
3. A entrada no log: um registro do Rekor que grava o certificado, o hash do artefato e a identidade OIDC em uma árvore de Merkle cuja raiz é publicada periodicamente.

### Confiança subjetiva: o GPG como mecanismo pré-institucional

O projeto do GPG tem uma propriedade fácil de ignorar em comparações técnicas: é um mecanismo de confiança *pré-institucional*. Duas partes podem estabelecer uma prova criptográfica de identidade e de acordo, admissível em juízo, antes que qualquer uma delas seja uma pessoa, uma entidade legal ou uma organização constituída.

Isso funciona porque a cadeia de confiança do GPG é *peer-to-peer* — você escolhe confiar em uma chave específica porque decidiu assim, não porque uma instituição respondeu por ela. A cadeia termina no seu próprio julgamento (confiança subjetiva) e, uma vez registrado esse julgamento (por exemplo, você importou a chave para o seu keyring), a matemática assume.

O projeto do Sigstore, por outro lado, termina em um *IdP OIDC* — normalmente GitHub, Google ou Microsoft. São atores institucionais com personalidade jurídica. Uma identidade de assinatura no Sigstore é *alguém por quem o IdP concordou em responder*. Isso é útil na maioria dos contextos comerciais, mas tem um pré-requisito: o IdP precisa estar disposto a emitir um token de identidade para você, o que geralmente exige que você tenha uma conta, um meio de pagamento, uma organização ou alguma outra âncora institucional.

Concretamente:

- **Contribuidores anônimos de OSS** podem assinar seu código com GPG, e os consumidores downstream podem fazer pinning do fingerprint deles, sem que ninguém precise ser uma pessoa ou uma empresa.
- O mesmo contribuidor provavelmente não consegue usar o Sigstore da mesma forma, porque não tem uma organização no GitHub ou âncora institucional equivalente à qual vincular sua identidade de assinatura.

Essa também é uma propriedade *jurídica* relevante. O fingerprint é, em muitas jurisdições, uma *prova admissível* de que determinado documento ou artefato foi assinado pelo detentor da chave privada correspondente. A cadeia de confiança é direta, sem intermediação, o que alguns sistemas jurídicos tratam como evidência de autoria mais forte do que uma atestação institucional que depende de um terceiro continuar confiável e responsabilizável. (Depende da jurisdição; isto não é aconselhamento jurídico.)

Isso não quer dizer "GPG > Sigstore" em termos gerais — a ancoragem institucional do Sigstore é uma vantagem em contextos comerciais. É um motivo para pensar em *que tipo de confiança você realmente precisa* antes de escolher um, e para reconhecer que os dois paradigmas são otimizados para cenários diferentes.

## Limites de cada caso de uso

**GPG é a escolha certa quando:**

- O artefato é consumido por um gerenciador de pacotes do sistema operacional (`dnf`, `yum`, `apt`, `zypper`, `pacman`). Eles têm verificação OpenPGP nativa e, por padrão, se recusam a instalar RPMs / DEBs sem assinatura.
- O ecossistema é conservador — RHEL, CentOS, Rocky, Debian, Ubuntu LTS, SUSE, Alpine, distribuições Linux embarcadas.
- Os consumidores são sysadmins que mantêm infraestrutura legada onde não há ferramentas de verificação do Sigstore.
- Quem assina não tem (ou não quer ter) uma identidade corporativa / de organização.

**Sigstore é a escolha certa quando:**

- O artefato é uma imagem de contêiner, um recurso do Kubernetes ou uma atestação de cadeia de suprimentos de software (SLSA / in-toto).
- O consumidor tem admission controllers do Kubernetes ou sistemas de CI/CD que já integram a verificação do Sigstore (`cosign verify`, `kyverno`, policy controllers etc.).
- A equipe quer trilhas de auditoria públicas e verificáveis de quem assinou o quê e quando — sem se comprometer com a disciplina de gestão de chaves de longo prazo.
- A equipe tem uma identidade institucional (uma organização no GitHub ou similar) na qual ancorar a identidade de assinatura.

**Nenhum dos dois sozinho é a escolha certa quando:** o artefato precisa ser consumível tanto em ecossistemas antigos (nível de sistema operacional) quanto novos (cloud-native). Veja "assinatura dupla" abaixo.

## Estratégia de assinatura dupla

**Assinatura dupla** (double-signing, às vezes chamada de dual-signing) significa produzir duas assinaturas independentes sobre o mesmo artefato: uma em cada paradigma. O consumidor verifica a assinatura compatível com as suas ferramentas; os consumidores do outro ecossistema verificam a deles; ninguém precisa mudar de ferramenta para aceitar o artefato.

Para um RPM, um pipeline típico:

1. Gerar o `.rpm` (sem assinatura).
2. **Camada GPG.** `rpmsign --addsign package.rpm` — embute um cabeçalho de assinatura OpenPGP nos metadados do RPM.
3. **Camada Sigstore.** `cosign sign-blob package.rpm` — produz uma assinatura separada (`sig`) e um certificado (`cert`) que referencia uma entrada do log do Rekor.
5. Publicar o artefato, o `sig` + `cert` + bundle do cosign e a chave pública GPG.

### Quando a assinatura dupla compensa

A assinatura dupla compensa o custo extra de CI / armazenamento quando:

- O artefato é consumido por **ambos** os ecossistemas (gerenciadores de pacotes do sistema operacional *e* ferramentas cloud-native de cadeia de suprimentos).
- A equipe consegue absorver a sobrecarga operacional: assinar duas vezes no CI, publicar dois conjuntos de artefatos, documentar dois caminhos de verificação.
- O modelo de ameaças da equipe abrange superfícies de ataque antigas e novas.

Equipes/projetos concretos em que isso funcionou: o Kubernetes upstream (assina imagens de contêiner com cosign, além de tarballs do código-fonte com GPG); várias distribuições Linux que entregam artefatos cloud-native junto com os pacotes do sistema operacional; o próprio projeto Sigstore.

### Quando a assinatura dupla é exagero

A assinatura dupla **não** compensa a sobrecarga quando:

- O público pertence exclusivamente a um ecossistema.
- O artefato não é reutilizado em outros contextos.
- A equipe não tem como arcar com o dobro de complexidade no CI.

### Notas sobre o pipeline híbrido

Se a assinatura dupla for adotada, há algumas considerações práticas:

- **A ordem importa.** Assine primeiro com GPG (o que modifica o cabeçalho do RPM); depois assine o RPM resultante com o cosign. Inverter a ordem faria o cosign assinar o estado anterior ao GPG, e a assinatura GPG não seria coberta pelo Rekor.
- **Cobertura do log de transparência.** O Rekor registra o hash do artefato tal como está no momento da assinatura. A assinatura do cosign cobre o RPM pós-GPG.
- **Custo da rotação de chaves.** A camada GPG ainda precisa de um plano de rotação de chaves; a camada Sigstore se rotaciona sozinha (os certificados têm vida curta). As duas camadas têm cadências operacionais independentes.
- **Documentação.** A equipe precisa manter a documentação de dois caminhos de verificação. O README / a documentação precisam trazer as receitas tanto de `rpm -K` quanto de `cosign verify-blob`.

## Adoção do Sigstore (2026)

O Sigstore foi graduado pela CNCF em 2023 e hoje é usado em produção por:

- **Kubernetes** upstream — artefatos de release e imagens de contêiner assinados.
- **GitHub** — a CLI `gh` pode assinar releases com o Cosign.
- **npm** — atestações baseadas em sigstore para pacotes npm.
- **Várias distribuições Linux** — junto com a assinatura GPG dos pacotes do sistema operacional.
- **O próprio projeto Sigstore** — assina seus binários com GPG e com Cosign.

## Limitações do Sigstore

Alguns pontos para ter em mente:

- **Confiabilidade do IdP OIDC.** A cadeia de confiança do Sigstore termina no provedor de identidade OIDC. Se a sua organização no GitHub for comprometida, um atacante pode emitir certificados de assinatura como se fosse você. A defesa é reforçar a identidade OIDC (segurança da organização, branch protection, 2FA obrigatório etc.).
- **Crescimento do Rekor.** A árvore de Merkle do Rekor é somente de acréscimo e cresce para sempre. Os nós completos do Rekor mantêm a árvore inteira; clientes leves podem verificar provas de inclusão contra um checkpoint publicado.
- **Janelas de verificação limitadas no tempo.** Os certificados do Fulcio expiram em ~10 minutos. As assinaturas se autoatestam no momento da assinatura, mas a validade contínua exige consultar o log de transparência.
- **(Ainda) sem suporte em gerenciadores de pacotes do sistema operacional.** Em 2026, `dnf`, `apt` etc. não verificam assinaturas do Cosign nativamente. Para distribuição no nível do sistema operacional, o GPG continua sendo o caminho.
- **Sem identidade pré-institucional.** O Sigstore precisa de uma âncora institucional. Um contribuidor anônimo de OSS que não tenha uma não consegue assinar com o Sigstore da mesma forma que assinaria com o GPG.

## O que ler em seguida

- [0. Visão geral do x-cmd/gpg](./0-x-cmd-gpg-overview.en.md) — o que é este repositório e qual é a política de manutenção.
- [1. O que é o GPG e como usá-lo?](./1-what-is-gpg-and-how-do-i-use-it.en.md) — introdução para usuários finais; o fingerprint como âncora de confiança.
- [3. Estratégia anual de chaves](./3-annual-key-strategy-explained.en.md) — trade-offs da rotação de chaves GPG de longo prazo; complementa a camada Sigstore se você adotar a assinatura dupla.
- [4. Convenções de nomenclatura de UID no GPG](./4-gpg-uid-naming-conventions.en.md) — ™/® em UIDs; o trabalho de defesa de marca se faz em outro lugar.
- [`CONTRIBUTING.md`](../CONTRIBUTING.md) — convenções do pipeline do lado do release, depois que uma estratégia de assinatura tiver sido escolhida.

## Fontes

- [Página inicial do projeto Sigstore](https://www.sigstore.dev/)
- [Documentação do Cosign](https://docs.sigstore.dev/policy-controller/overview)
- [Fulcio — a CA do Sigstore](https://github.com/sigstore/Fulcio)
- [Rekor — o log de transparência do Sigstore](https://github.com/sigstore/Rekor)
- [RFC 4880 — OpenPGP Message Format](https://datatracker.ietf.org/doc/html/rfc4880)
