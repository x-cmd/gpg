---
x-title: "Estratégia de chaves anuais — exploração de desenho"
x-desc: "Um desenho que a equipa x-cmd está a ponderar: a divisão em duas chaves (comunidade + anual), o porquê de «sem expiração» a nível criptográfico, mas «rotação anual» a nível operacional, e o ciclo de vida de reempacotamento / reassinatura para utilizadores que precisem de um artefacto antigo reassinado com a chave do ano corrente. **Apenas exploratório — ainda não implementado.**"
x-sidebar: "Estratégia de chaves anuais — exploração de desenho"
x-keywords: "chave anual, empresa, cadeia de fornecimento, sem expiração, rotação, reempacotar, reassinar, lts, isolamento anual, key-2026, exploração de desenho"
x-json-ld:
  '@context': https://schema.org
  '@graph':
    - '@type': TechArticle
      headline: "Estratégia de chaves anuais — exploração de desenho"
      inLanguage: 'pt-PT'
      about: "Estratégia de chaves da cadeia de fornecimento do x-cmd em fase de exploração"
---

# Estratégia de chaves anuais — exploração de um desenho

> **Estado: exploratório.** À data em que isto é escrito, a equipa x-cmd ainda não adotou um pipeline de lançamento com várias chaves. Este artigo percorre um desenho *candidato* — como seria a divisão em duas chaves, porque é que "sem expiração" do ponto de vista criptográfico mas "rotação anual" do ponto de vista operacional é uma forma defensável e como funcionaria o ciclo de reempacotamento / nova assinatura — e é apresentado como análise, não como descrição do que está hoje em produção. Leia o resto do artigo como "se adotássemos este desenho, eis como se comportaria e que compromissos criaria".

O desenho candidato tem duas partes que, à primeira vista, parecem invulgares: duas chaves publicadas em vez de uma, sendo que uma delas é rodada em cada ano civil, mas está criptograficamente configurada para nunca expirar. Este artigo é a análise detalhada. Explica porque é que o desenho teria essa forma, contra o que protege cada decisão e onde estariam as lacunas intencionais.

## O modelo de duas chaves (candidato)

Neste desenho, cada lançamento distribuiria dois artefactos assinados:

| Artefacto                         | Assinado por      | Finalidade                                                           |
| ---                               | ---               | ---                                                                  |
| `x-cmd.rpm` / `x-cmd.deb`         | chave `official`  | Edição comunitária. Uma única importação, e todas as atualizações futuras são verificadas em silêncio. |
| `x-cmd-annual-<year>.rpm` / `.deb`| chave `key-<year>` | Edição de conformidade. Isolamento anual para auditorias financeiras / governamentais. |

Ambas as chaves residiriam neste repositório, em `keyring/`, ambas documentadas no `index.tsv` e ambas agregadas em `keyring/keyring.asc`. O desenho prevê a publicação das duas porque os dois públicos têm modelos de ameaças e restrições operacionais diferentes — juntá-los numa só chave obrigaria um deles a aceitar os compromissos do outro.

A edição comunitária seria otimizada para **atualizações sem atrito**. O utilizador instala o pacote uma vez, a chave mestra é importada e todos os pacotes subsequentes — incluindo correções de segurança, versões de manutenção e subidas de versão — são verificados em silêncio, sem qualquer intervenção do utilizador. Não haveria a tarefa de "renovar a chave todos os anos", nem um momento ligado ao calendário em que um sistema sem vigilância começasse subitamente a falhar as verificações de assinatura.

A edição anual seria otimizada para uma **auditabilidade estrita ano a ano**. Uma equipa financeira ou governamental precisa de poder afirmar que "tudo o que implementámos em 2026 foi assinado pela chave de isolamento de 2026, e essa chave nunca assinou nada de 2025 ou de 2027". O custo é uma rotação de chaves anual; o benefício é um rasto de auditoria limpo por ano.

## "Sem expiração" na criptografia, "anual" na operação

A parte mais contraintuitiva do desenho é a expiração da chave anual: **não teria nenhuma**. Do ponto de vista criptográfico, a chave privada seria configurada para nunca expirar. Do ponto de vista operacional, seria tratada como se tivesse expirado — a chave privada `key-2026` assina apenas artefactos de 2026 e, na viragem do ano, a metade privada é "selada" (deixa de poder ser usada para novas assinaturas) e a `key-2027` assume o seu lugar.

Há duas forças opostas na origem disto:

### A higiene criptográfica quer uma expiração rígida

A prática habitual do GPG é definir uma data de expiração na chave, para que, no pior caso de comprometimento, os danos sejam limitados no tempo. Depois da expiração, mesmo um atacante na posse da chave privada não consegue forjar assinaturas que os clientes aceitem (partindo do princípio de que o cliente verifica a expiração).

### A operação detesta uma expiração rígida em produção

Num ambiente empresarial, uma expiração rígida cria uma fronteira de SLA rígida. No momento em que a chave expira, todos os sistemas com um artefacto assinado por ela começam a falhar o `gpg --verify` nas análises de segurança de rotina — mesmo os que estão a meio de uma atualização, a meio de um rollback ou simplesmente sem vigilância. Um alerta de "chave expirada" às 2 da manhã de um domingo num ambiente de produção sem vigilância é um incidente à espera de acontecer e uma disputa de créditos de serviço à espera de ser apresentada.

### O compromisso em ponderação

O desenho escolhe o melhor dos dois mundos: **sem expiração criptográfica, com isolamento operacional estrito**. A chave privada `key-2026` nunca expiraria na prática; os clientes com artefactos instalados de um e de outro lado da fronteira 2026 → 2027 continuariam a verificar ambos. Mas a metade privada é fisicamente selada no final do ano, para não poder assinar nada de novo, e uma nova `key-2027` assume os artefactos de 2027. Cada rasto de auditoria anual mantém-se limpo, porque nenhum artefacto é assinado por ambas as chaves.

Os consumidores verificariam artefactos de um e de outro lado da rotação sem nunca depararem com um erro de "chave expirada", enquanto cada registo de auditoria anual indica sem ambiguidade que chave assinou o quê.

## Porque não 398 / 397 / 380 dias

Estes números — em particular o 398 — estão ligados ao ecossistema da Web PKI (certificados SSL/TLS). O CA/Browser Forum encurtou o tempo de vida dos certificados TLS públicos, ao longo de 2026, para menos de 200 dias. A assinatura de código é um ecossistema à parte, não está sujeita a esse calendário, mas reutilizar o antigo número de 398 dias no contexto da assinatura de código parece um copiar e colar da norma errada. Um revisor de segurança atento concluiria, na avaliação global da postura, que "a equipa não percebe que normas se aplicam a quê".

Uma fronteira clara por ano civil (`365 days` em termos de negócio, "sem expiração" em termos criptográficos) transmite uma decisão deliberada e intencional. Também se alinha com a forma como as equipas de aquisições financeiras / governamentais já estruturam os seus ciclos anuais de auditoria — a rotação técnica coincide com o ano comercial, o que permite explicá-la a partes interessadas não técnicas.

## As chaves antigas continuam disponíveis após a rotação

Se a automatização de um consumidor remover a antiga chave anual na viragem do ano, todos os sistemas com um artefacto mais antigo instalado começarão a falhar as suas próprias análises diárias de assinaturas ("signed-by-key unknown"), e uma análise de segurança de rotina transforma-se numa interrupção de produção.

A posição neutra do desenho: o repositório publica tanto a chave atual (em `keyring/`) como todas as chaves anuais históricas (em `keyring/archive/`). Os consumidores podem verificar artefactos de um e de outro lado da rotação sem nunca depararem com um erro de "chave em falta". Esta é a autonomia que deixamos ao utilizador — o papel da equipa termina em "disponibilizar os bytes"; o operador decide a política local.

Se um determinado regime de conformidade exigir a eliminação das chaves históricas a dado momento, cabe ao operador decidir isso nos seus próprios sistemas — a equipa não toma posição. A responsabilidade por uma "incompatibilidade com a sua conformidade" pertence ao operador que fez a escolha.

## Ciclo de reempacotamento / nova assinatura (em ponderação)

Um cliente empresarial quer, em 2027, instalar um artefacto da época de 2025. A assinatura original do artefacto foi feita com a `key-2025`, que o cliente pode ou não ter importado. Mesmo que a tenha, pode querer que o artefacto seja novamente assinado com a `key-2027`, para que o registo de auditoria de 2027 fique limpo.

O desenho suporta isto através de um **ciclo de reempacotamento / nova assinatura**: um artefacto antigo pode ser novamente assinado com a chave do ano em curso sem recompilar nem modificar o binário original. O workflow de CI executaria `rpmsign --addsign` sobre o artefacto do lançamento existente para lhe apor um novo cabeçalho de assinatura; os bytes dentro do pacote não se alteram. O pacote novamente assinado seria publicado como um novo artefacto, e ambas as versões (a original, assinada com a key-2025, e a nova, assinada com a key-2027) permanecem no histórico de lançamentos.

### Novas assinaturas a pedido

As compilações antigas novamente assinadas seriam alojadas publicamente ao lado das versões com a assinatura original, para que os consumidores possam escolher a que corresponde às chaves que importaram.

A equipa não voltaria a assinar proativamente todos os artefactos históricos em cada ciclo de lançamento. Qualquer pessoa pode verificar qualquer artefacto histórico com a chave histórica correspondente em `keyring/archive/` — é o comportamento predefinido do GPG e não exige qualquer ação da equipa. Os clientes que queiram que a equipa assuma o trabalho de voltar a assinar podem pedi-lo para artefactos específicos através dos canais de suporte da equipa; se e com que rapidez uma dada nova assinatura é feita depende da relação de manutenção com esse cliente.

## Como isto *seria* mapeado no `index.tsv` (ilustrativo)

O desenho de duas chaves residiria inteiramente no manifesto do repositório. **A tabela seguinte é apenas ilustrativa — hoje não existem tais linhas no `index.tsv`.** Serve para mostrar como seria o esquema se a equipa adotasse o desenho:

```tsv
handle          uid              fingerprint    created     purpose
official        <uid>            <fingerprint>  <date>      release-signing,package-signing
key-2026        <uid>            <fingerprint>  <date>      package-signing-yearly
key-2027        <uid>            <fingerprint>  <date>      package-signing-yearly
```

Neste desenho, a `key-2025` e as dos anos anteriores passariam para `keyring/archive/` depois de rodadas.

Um consumidor que queira verificar o `x-cmd-annual-2026.rpm`:

```sh
# Pull the 2026 annual key directly
curl -fsSL https://raw.githubusercontent.com/x-cmd/gpg/main/keyring/key-2026.asc \
  | gpg --import

# Confirm the fingerprint matches index.tsv
awk -F'\t' '$1=="key-2026" { print $3 }' index.tsv

# Verify the package
rpm -K x-cmd-annual-2026.rpm
```

Um consumidor que queira verificar tanto o `x-cmd.rpm` (comunidade) como o `x-cmd-annual-2026.rpm` (conformidade):

```sh
# Pull both keys via the aggregate
curl -fsSL https://raw.githubusercontent.com/x-cmd/gpg/main/keyring/keyring.asc \
  | gpg --import

# Verify both packages
rpm -K x-cmd.rpm
rpm -K x-cmd-annual-2026.rpm
```

## O que ler a seguir

- [5. Verificar uma chave](./1-what-is-gpg-and-how-do-i-use-it.en.md) — a receita em três passos: transferir → importar → comparar, com destaque para as armadilhas da chave sósia e da cache da CDN.
- [6. Três formas de consumir o porta-chaves](./1-what-is-gpg-and-how-do-i-use-it.en.md) — curl direto, `x gpg` e o redirecionamento GitHub-Pages-via-x-cmd.com.
- [7. Assinar um RPM com GPG](./2-publishing-your-own-gpg-keyring.md) — o tutorial prático de `rpmsign` que o ciclo de reempacotamento / nova assinatura acima invocaria no momento do lançamento.
