---
x-title: "Sigstore, Cosign e dupla assinatura"
x-desc: "Um único artigo abrangente sobre o Sigstore — o que é o Sigstore, o que é o Cosign, como se articulam o Fulcio e o Rekor; cenários de utilizador final para verificar artefactos assinados com Sigstore; comparação com o GPG; a distinção da confiança pré-institucional; a estratégia de dupla assinatura e quando compensa. **Independente de qualquer projeto; exploratório.**"
x-sidebar: "Sigstore, Cosign e dupla assinatura"
x-keywords: "sigstore, cosign, fulcio, rekor, transparency log, keyless signing, oci, container, slsa, supply chain, gpg vs sigstore, double-signing, dual signing, cncf, cosign verify, end user"
x-json-ld:
  '@context': https://schema.org
  '@graph':
    - '@type': TechArticle
      headline: "Sigstore, Cosign e dupla assinatura"
      inLanguage: 'pt-PT'
      about: "O ecossistema Sigstore / Cosign, comparação com o GPG e dupla assinatura"
---

# Sigstore, Cosign e assinatura dupla

Em 2026, dois paradigmas de assinatura distintos dominam a segurança da cadeia de fornecimento de software. O **GPG** é a norma de facto para assinar software desde os anos 90; o **Sigstore** é um ecossistema mais recente (2021+), centrado na assinatura *keyless* (sem chaves), apoiada num fornecedor de identidade OIDC e num registo de transparência público. Este é o artigo unificado sobre o Sigstore: visita guiada ao ecossistema (Cosign / Fulcio / Rekor), cenários de verificação pelo utilizador final, comparação com o GPG, a distinção da confiança pré-institucional e a estratégia de assinatura dupla.

> **Estado: exploratório.** À data em que este texto foi escrito, a equipa x-cmd ainda não adotou nenhuma das abordagens para assinar versões reais.

## Cenários de utilizador final: verificar artefactos assinados com o Sigstore

Se és um utilizador final a verificar um artefacto assinado com o Sigstore (uma imagem de contentor OCI, um blob acompanhado do resultado de `cosign sign-blob`, etc.), o fluxo típico é o seguinte:

### Cenário A: verificar uma imagem de contentor

```sh
# Install cosign (https://docs.sigstore.dev/cosign/installation/)
# Then:
cosign verify --keyless \
  ghcr.io/example/app:v1.2.3 \
  --certificate-identity-regexp '^https://github.com/example/.*$' \
  --certificate-oidc-issuer 'https://token.actions.githubusercontent.com'
```

Isto confirma que:

1. A assinatura foi produzida com um certificado emitido pelo Fulcio com o emissor OIDC esperado (neste caso, o GitHub Actions).
2. A identidade do certificado corresponde ao padrão esperado (neste caso, qualquer coisa sob `github.com/example/`).
3. A assinatura está registada no Rekor com uma prova de inclusão válida.
4. O digest da imagem corresponde ao digest assinado.

O resultado esperado termina em `Verified OK`. Qualquer outra coisa — `FAILED to verify`, uma identidade OIDC inesperada — significa que deves parar e investigar.

### Cenário B: verificar um blob com sig + cert + bundle separados

Para artefactos que não são imagens de contentor (um RPM, um tarball de uma versão, um binário), quem publica costuma distribuir a assinatura em três ficheiros separados, a par do artefacto:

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

O resultado esperado termina em `Verified OK`.

### Cenário C: confirmar a identidade OIDC

A identidade OIDC é o mais importante a verificar: é o equivalente criptográfico da «assinatura» de quem publica no Sigstore. Uma identidade de assinatura típica de CI:

```text
https://github.com/example/app/.github/workflows/release.yml@refs/tags/v1.2.3
```

Quem publica diz-te o que esperar; tu fixas esse valor literalmente em `cosign verify`. Se o campo de identidade do certificado não corresponder, a assinatura foi produzida por outra coisa — possivelmente um atacante que, por acaso, controlava a conta OIDC naquele momento.

### Armadilhas comuns (utilizador final)

- **Regex errada para a identidade OIDC.** Um padrão demasiado permissivo (`.*example.*`) aceita mais do que pretendias. Restringe-o especificamente ao workflow / repositório em que confias.
- **`--certificate-identity-regexp` desatualizada.** Se quem publica mudar o caminho do ficheiro do workflow, a regex deixa de corresponder. Atualiza-a a cada nova versão.
- **Bundle em falta.** Sem `--bundle`, o cosign recorre ao Rekor público para obter os dados, o que serve para utilizadores finais, mas é mais lento. Quem distribui artefactos para uso offline deve incluir a prova de inclusão no bundle.
- **Confundir o Cosign com o Docker Content Trust.** São ecossistemas diferentes; `cosign verify` não verifica assinaturas `DOCKER_CONTENT_TRUST`, e vice-versa.

## Resumo num parágrafo

O **Sigstore** é um projeto (originalmente da Google, agora um projeto graduado da CNCF, sob a alçada da Linux Foundation) que permite assinar software *sem chaves* — certificados de curta duração associados a identidades OIDC, registados num log público apenas de acréscimo, com ferramentas de verificação. O **Cosign** é a ferramenta de linha de comandos do Sigstore para assinar e verificar imagens de contentores, blobs, atestações e artefactos semelhantes. O **Fulcio** é a autoridade de certificação que emite os certificados de assinatura de curta duração. O **Rekor** é o registo de transparência que regista publicamente cada evento de assinatura. Em conjunto, permitem que uma equipa publique artefactos assinados *sem gerir qualquer chave privada de longo prazo* — a contrapartida é que a identidade de assinatura fica ancorada num fornecedor de identidade OIDC (normalmente o GitHub ou a Google), e não numa chave na posse da equipa.

## As três peças

![cosign](https://repo.x-cmd.io/cosign.svg)

### Cosign — a linha de comandos

O Cosign é a ferramenta com que o utilizador interage. Faz duas coisas: **assinar** (produzir uma assinatura, um certificado e uma entrada no registo de transparência) e **verificar** (confirmar que uma assinatura foi produzida por uma determinada identidade e está registada no Rekor).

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

`--keyless` é a predefinição em 2026 — a grande vantagem do Sigstore é precisamente não precisares de uma chave privada de longo prazo.

### Fulcio — a autoridade de certificação

O Fulcio é a CA que emite os certificados de assinatura de curta duração. Quando executas `cosign sign --keyless`:

1. O Cosign pede ao teu fornecedor de identidade OIDC (normalmente o GitHub Actions ou `gh auth login`) um token de identidade OIDC — um JWT assinado que afirma «sou o utilizador X na organização Y».
2. O Cosign envia esse token ao Fulcio.
3. O Fulcio verifica o token OIDC e emite um certificado de assinatura X.509 que associa a identidade OIDC (p. ex., `https://github.com/example/.github/workflows/release.yml@refs/tags/v1.2.3`) a uma nova chave pública, gerada para este evento de assinatura.
4. O certificado expira ao fim de ~10 minutos (por predefinição, o Fulcio está configurado com tempos de vida curtos para os certificados).
5. O Cosign usa a chave privada correspondente para assinar o artefacto e depois deita-a fora.

O artefacto assinado, a assinatura e o certificado são então enviados para o Rekor, para registo de transparência.

### Rekor — o registo de transparência

O Rekor é uma árvore de Merkle apenas de acréscimo, ligada por hashes, com todos os eventos de assinatura processados pela rede Sigstore. Cada evento de assinatura do Cosign junta a assinatura, o certificado e o hash do artefacto e submete-os como uma entrada no Rekor; o Rekor devolve uma prova de inclusão que liga a entrada à raiz de Merkle.

Consequências práticas:

- Cada evento de assinatura é **público** e **qualquer adulteração é detetável**.
- O Rekor cresce para sempre; os nós completos guardam a árvore inteira.
- O Rekor é operado pelo projeto Sigstore; os clientes comunicam com uma instância pública em `rekor.sigstore.dev`, mas também podem executar a sua própria.

### Ferramentas de apoio

Há mais algumas ferramentas que completam o ecossistema:

- **gitsign** — assina commits Git usando o Sigstore (Cosign + Fulcio + Rekor) em vez do GPG. Um substituto direto de `git commit -S`.
- **integração com policy-controller / kyverno** — webhooks de admissão do Kubernetes que rejeitam qualquer imagem assinada com o Cosign cuja assinatura não seja validada face à identidade configurada.
- **proveniência SLSA** — as ferramentas do Sigstore são frequentemente usadas para assinar e verificar atestações de proveniência SLSA (in-toto), a par das assinaturas dos artefactos.
- **integração com The Update Framework (TUF)** — os metadados assinados do TUF podem ser assinados com o Cosign.

## Fluxo típico de assinatura e verificação

### Assinar (lado de quem publica)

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

### Verificar (lado de quem consome)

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

Cada passo pode ser verificado de forma independente.

## Sigstore vs. GPG

| Dimensão                  | GPG (tradicional)                                              | Sigstore (keyless)                                                  |
| ---                       | ---                                                            | ---                                                                  |
| **Mecanismo central**     | Assina com uma chave privada de longo prazo; verifica com a chave pública correspondente. | Assina com um certificado de curta duração (~10 min) associado a uma identidade OIDC; verifica através da cadeia de certificados e da entrada no registo de transparência. |
| **Encargo com credenciais** | Uma chave privada de longo prazo que tem de ser gerada, distribuída, rodada e protegida. Uma fuga = risco de falsificação retroativa durante toda a vida útil da chave. | Sem chave de longo prazo. É gerado um novo par de chaves por cada evento de assinatura, dentro do processo de assinatura; a metade privada é destruída logo a seguir. |
| **Raiz de confiança**     | A chave pública, entregue por um canal de confiança (HTTPS a partir de um domínio controlado pela equipa), mais tudo o que o consumidor importar para o seu keyring. | O fornecedor de identidade OIDC (GitHub, Google, etc.) que atesta a identidade de assinatura, mais o registo de transparência do Sigstore (Rekor), que regista publicamente cada evento de assinatura. |
| **Auditoria / não repúdio** | Fraca: uma assinatura diz «esta chave assinou este artefacto», mas não te diz onde nem quando de forma pública e verificável. | Forte: cada assinatura é replicada no Rekor com a identidade OIDC, o hash do artefacto e um carimbo temporal. Qualquer pessoa pode auditar quem assinou o quê, quando e com que identidade. |
| **Integração no ecossistema** | Nativo em RPM / DEB / Apt / Pacman. A verificação está integrada nos gestores de pacotes ao nível do SO. | Nativo em imagens de contentores OCI, controladores de admissão do Kubernetes, pacotes npm e atestações do GitHub Actions. Suporte limitado em gestores de pacotes ao nível do SO em 2026. |
| **Revogação**             | Possível através do certificado de revogação OpenPGP, mas a distribuição da própria revogação é um problema a resolver manualmente. | Implícita: os certificados são, por conceção, de curta duração; a revogação é automática (sem novo certificado = sem nova assinatura). |
| **Substrato de confiança** | Entre pares — qualquer pessoa pode assinar, qualquer pessoa pode fixar; funciona para indivíduos e projetos pré-institucionais. | Institucional — ancorado num fornecedor de identidade OIDC (GitHub, Google, …); exige ser uma entidade conhecida. |

### Análise da raiz de confiança

**A cadeia de confiança do GPG** passa por três camadas:

1. A matemática: a validade da assinatura (sempre verdadeira se o par de chaves não tiver sido adulterado).
2. A chave: os *bytes específicos* da chave pública que o consumidor importa. A impressão digital é um compromisso de 160 bits; se tiveres os bytes certos, ficas criptograficamente vinculado a quem os produziu.
3. O canal: a forma como o consumidor obteve esses bytes. É aqui que reside a confiança real — `https://x-cmd.com/gpg/`, tarballs de versões assinados, um curl verificado por USB. Defesa: confiar no canal
+ fixar a impressão digital.

**A cadeia de confiança do Sigstore** passa por:

1. A matemática: a validade da assinatura face ao certificado de curta duração.
2. O certificado: um certificado x.509 emitido pelo Fulcio que associa uma identidade OIDC a uma chave pública gerada para este único evento de assinatura.
3. A entrada no registo: um registo do Rekor que inscreve o certificado, o hash do artefacto e a identidade OIDC numa árvore de Merkle cuja raiz é publicada periodicamente.

### Confiança subjetiva: o GPG como mecanismo pré-institucional

A conceção do GPG tem uma propriedade que é fácil ignorar em comparações técnicas: é um mecanismo de confiança *pré-institucional*. Duas partes podem estabelecer prova criptográfica de identidade e de acordo, admissível em tribunal, antes de qualquer uma delas ser uma pessoa, uma entidade jurídica ou uma organização constituída.

Isto funciona porque a cadeia de confiança do GPG é *entre pares* — escolhes confiar numa chave específica porque assim o decidiste, e não porque uma instituição a avalizou. A cadeia assenta, em última instância, no teu próprio juízo (confiança subjetiva) e, uma vez registado esse juízo (p. ex., importaste a chave para o teu keyring), a matemática trata do resto.

A conceção do Sigstore, pelo contrário, assenta em última instância num *IdP OIDC* — normalmente o GitHub, a Google ou a Microsoft. São atores institucionais com personalidade jurídica. Uma identidade de assinatura no Sigstore é *alguém que o IdP aceitou avalizar*. Isso é útil na maioria dos contextos comerciais, mas tem um pré-requisito: o IdP tem de estar disposto a emitir-te um token de identidade, o que normalmente exige que tenhas uma conta, um meio de pagamento, uma organização ou outra âncora institucional.

Em concreto:

- **Contribuidores anónimos de OSS** podem assinar o seu código com GPG, e os consumidores a jusante podem fixar a respetiva impressão digital, sem que ninguém tenha de ser uma pessoa ou uma empresa.
- O mesmo contribuidor provavelmente não consegue usar o Sigstore da mesma forma, porque não tem uma organização no GitHub nem uma âncora institucional equivalente à qual associar a sua identidade de assinatura.

Trata-se também de uma propriedade *jurídica* relevante. Em muitas jurisdições, a impressão digital é *prova admissível* de que um determinado documento ou artefacto foi assinado pelo detentor da chave privada correspondente. A cadeia de confiança é direta, sem intermediários, o que alguns enquadramentos jurídicos consideram uma prova de autoria mais forte do que uma atestação institucional, que depende de um terceiro se manter fiável e responsável. (Depende da jurisdição; isto não constitui aconselhamento jurídico.)

Isto não significa que «GPG > Sigstore» em termos gerais — a ancoragem institucional do Sigstore é uma vantagem em contextos comerciais. É uma razão para pensares no *tipo de confiança de que realmente precisas* antes de escolheres um deles, e para reconheceres que os dois paradigmas estão otimizados para cenários diferentes.

## Fronteiras entre casos de utilização

**O GPG é a escolha certa quando:**

- O artefacto é consumido por um gestor de pacotes ao nível do SO (`dnf`, `yum`, `apt`, `zypper`, `pacman`). Estes têm verificação OpenPGP nativa e, por predefinição, recusam-se a instalar RPMs / DEBs não assinados.
- O ecossistema é conservador — RHEL, CentOS, Rocky, Debian, Ubuntu LTS, SUSE, Alpine, distribuições Linux embebidas.
- Os consumidores são administradores de sistemas que gerem infraestrutura legada onde não há ferramentas de verificação do Sigstore.
- O signatário não tem (ou não quer ter) uma identidade empresarial / de organização.

**O Sigstore é a escolha certa quando:**

- O artefacto é uma imagem de contentor, um recurso do Kubernetes ou uma atestação da cadeia de fornecimento de software (SLSA / in-toto).
- O consumidor tem controladores de admissão do Kubernetes ou sistemas de CI/CD que já integram a verificação do Sigstore (`cosign verify`, `kyverno`, controladores de políticas, etc.).
- A equipa quer registos de auditoria públicos e verificáveis de quem assinou o quê e quando — sem se comprometer com a disciplina de gestão de chaves a longo prazo.
- A equipa tem uma identidade institucional (uma organização no GitHub ou semelhante) onde ancorar a identidade de assinatura.

**Nenhum deles é, por si só, a escolha certa quando:** o artefacto tem de poder ser consumido tanto em ecossistemas antigos (ao nível do SO) como novos (cloud-native). Vê «assinatura dupla» mais abaixo.

## Estratégia de assinatura dupla

**Assinatura dupla** (em inglês, *double-signing* ou *dual-signing*) significa produzir duas assinaturas independentes para o mesmo artefacto: uma em cada paradigma. Cada consumidor verifica a assinatura adequada às suas ferramentas; os consumidores do outro ecossistema verificam a deles; ninguém tem de mudar de ferramentas para aceitar o artefacto.

Para um RPM, um pipeline típico:

1. Compilar o `.rpm` (sem assinatura).
2. **Camada GPG.** `rpmsign --addsign package.rpm` — incorpora um cabeçalho de assinatura OpenPGP nos metadados do RPM.
3. **Camada Sigstore.** `cosign sign-blob package.rpm` — produz uma assinatura separada (`sig`) e um certificado (`cert`) que remetem para uma entrada no registo Rekor.
5. Publicar o artefacto, os ficheiros `sig` + `cert` + bundle do cosign e a chave pública GPG.

### Quando a assinatura dupla compensa

A assinatura dupla compensa o custo adicional de CI / armazenamento quando:

- O artefacto é consumido por **ambos** os ecossistemas (gestores de pacotes ao nível do SO *e* ferramentas cloud-native de cadeia de fornecimento).
- A equipa consegue absorver a sobrecarga operacional: assinar duas vezes na CI, publicar dois conjuntos de artefactos, documentar dois caminhos de verificação.
- O modelo de ameaças da equipa abrange superfícies de ataque antigas e novas.

Exemplos concretos de equipas/projetos em que isto resultou: o Kubernetes upstream (assina as imagens de contentores com o cosign e os tarballs de código-fonte com GPG); várias distribuições Linux que distribuem artefactos cloud-native a par dos pacotes do SO; o próprio projeto Sigstore.

### Quando a assinatura dupla é um exagero

A assinatura dupla **não** compensa a sobrecarga quando:

- O público pertence exclusivamente a um dos ecossistemas.
- O artefacto não é reutilizado noutros contextos.
- A equipa não consegue suportar o dobro da complexidade na CI.

### Notas sobre o pipeline híbrido

Caso se adote a assinatura dupla, há algumas considerações práticas:

- **A ordem importa.** Assina primeiro com GPG (o que modifica o cabeçalho do RPM); depois, assina o RPM resultante com o cosign. Invertendo a ordem, o cosign estaria a assinar o estado anterior ao GPG e a assinatura GPG não ficaria abrangida pelo Rekor.
- **Cobertura do registo de transparência.** O Rekor regista o hash do artefacto tal como está no momento da assinatura. A assinatura do cosign abrange o RPM já assinado com GPG.
- **Custo da rotação de chaves.** A camada GPG continua a precisar de um plano de rotação de chaves; a camada Sigstore faz a rotação sozinha (os certificados são de curta duração). As duas camadas têm cadências operacionais independentes.
- **Documentação.** A equipa tem de manter documentação para dois caminhos de verificação. O README / a documentação precisam de instruções tanto para `rpm -K` como para `cosign verify-blob`.

## Adoção do Sigstore (2026)

O Sigstore tornou-se um projeto graduado da CNCF em 2023 e é hoje usado em produção por:

- **Kubernetes** upstream — artefactos de versão e imagens de contentores assinados.
- **GitHub** — a linha de comandos `gh` pode assinar versões com o Cosign.
- **npm** — atestações baseadas no sigstore para pacotes npm.
- **Várias distribuições Linux** — a par da assinatura GPG dos pacotes ao nível do SO.
- **O próprio projeto Sigstore** — assina os seus binários com GPG e com Cosign.

## Limitações do Sigstore

Alguns aspetos a ter em conta:

- **Fiabilidade do IdP OIDC.** A cadeia de confiança do Sigstore assenta, em última instância, no fornecedor de identidade OIDC. Se a tua organização no GitHub for comprometida, um atacante pode gerar certificados de assinatura em teu nome. A defesa passa por reforçar a identidade OIDC (segurança da organização, proteção de ramos, 2FA obrigatória, etc.).
- **Crescimento do Rekor.** A árvore de Merkle do Rekor é apenas de acréscimo e cresce para sempre. Os nós completos do Rekor guardam a árvore inteira; os clientes leves podem verificar provas de inclusão face a um checkpoint publicado.
- **Janelas de verificação limitadas no tempo.** Os certificados do Fulcio expiram em ~10 minutos. As assinaturas atestam-se a si próprias no momento em que são criadas, mas a sua validade posterior exige a consulta do registo de transparência.
- **Sem suporte em gestores de pacotes ao nível do SO (ainda).** Em 2026, o `dnf`, o `apt`, etc. não verificam nativamente assinaturas do Cosign. Para a distribuição ao nível do SO, o GPG continua a ser o caminho.
- **Sem identidade pré-institucional.** O Sigstore precisa de uma âncora institucional. Um contribuidor anónimo de OSS que não a tenha não pode assinar com o Sigstore da mesma forma que assinaria com GPG.

## O que ler a seguir

- [0. Visão geral do x-cmd/gpg](./0-x-cmd-gpg-overview.en.md) — o que é este repositório e qual a política de manutenção.
- [1. O que é o GPG e como o uso?](./1-what-is-gpg-and-how-do-i-use-it.en.md) — introdução para utilizadores finais; a impressão digital como âncora de confiança.
- [3. Estratégia anual de chaves](./3-annual-key-strategy-explained.en.md) — compromissos da rotação de chaves GPG a longo prazo; complementa a camada Sigstore se adotares a assinatura dupla.
- [4. Convenções de nomes de UID no GPG](./4-gpg-uid-naming-conventions.en.md) — ™/® em UIDs; o trabalho de defesa da marca faz-se noutro lado.
- [`CONTRIBUTING.md`](../CONTRIBUTING.md) — convenções do pipeline do lado das versões, depois de escolhida uma estratégia de assinatura.

## Fontes

- [Página principal do projeto Sigstore](https://www.sigstore.dev/)
- [Documentação do Cosign](https://docs.sigstore.dev/policy-controller/overview)
- [Fulcio — a CA do Sigstore](https://github.com/sigstore/Fulcio)
- [Rekor — o registo de transparência do Sigstore](https://github.com/sigstore/Rekor)
- [RFC 4880 — OpenPGP Message Format](https://datatracker.ietf.org/doc/html/rfc4880)
