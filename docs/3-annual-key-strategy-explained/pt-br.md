---
x-title: "Estratégia de chaves anuais — exploração de design"
x-desc: "Um design que a equipe x-cmd está considerando: a divisão em duas chaves (comunidade + anual), por que \"sem expiração\" criptograficamente, mas \"rotação anual\" operacionalmente, e o ciclo de vida de reempacotamento / reassinatura para usuários que precisam que um artefato antigo seja reassinado com a chave do ano corrente. **Apenas exploratório — ainda não implementado.**"
x-sidebar: "Estratégia de chaves anuais — exploração de design"
x-keywords: "chave anual, corporativo, cadeia de suprimentos, sem expiração, rotação, reempacotamento, reassinatura, lts, isolamento anual, key-2026, exploração de design"
x-json-ld:
  '@context': https://schema.org
  '@graph':
    - '@type': TechArticle
      headline: "Estratégia de chaves anuais — exploração de design"
      inLanguage: 'pt-BR'
      about: "Estratégia de chaves para a cadeia de suprimentos do x-cmd em fase de exploração"
---

# Estratégia de chave anual — exploração do projeto

> **Status: exploratório.** Até o momento, a equipe x-cmd ainda não adotou um pipeline de release com várias chaves. Este artigo percorre um projeto *candidato* — como seria a divisão em duas chaves, por que "sem expiração" criptograficamente, mas "rotação anual" operacionalmente, é um formato defensável e como funcionaria o ciclo de reempacotamento / nova assinatura — e é oferecido como análise, não como descrição do que está em produção hoje. Leia o restante do artigo como "se adotássemos este projeto, é assim que ele se comportaria e estes seriam os trade-offs que criaria".

O projeto candidato tem duas partes que parecem incomuns à primeira vista: duas chaves publicadas em vez de uma, sendo uma delas rotacionada a cada ano civil, mas configurada criptograficamente para nunca expirar. Este artigo é a análise detalhada. Ele explica por que o projeto teria esse formato, contra o que cada decisão protege e onde ficariam as lacunas intencionais.

## O modelo de duas chaves (candidato)

Nesse projeto, cada release entregaria dois artefatos assinados:

| Artefato                          | Assinado por      | Finalidade                                                           |
| ---                               | ---               | ---                                                                  |
| `x-cmd.rpm` / `x-cmd.deb`         | chave `official`  | Edição da comunidade. Uma importação, e toda atualização futura é verificada silenciosamente. |
| `x-cmd-annual-<year>.rpm` / `.deb`| chave `key-<year>` | Edição de conformidade. Isolamento anual para auditorias dos setores financeiro / público. |

As duas chaves ficariam neste repositório em `keyring/`, documentadas no `index.tsv` e agregadas em `keyring/keyring.asc`. O projeto prevê publicar ambas porque os dois públicos têm modelos de ameaças e restrições operacionais diferentes — juntá-los em uma única chave forçaria um público a aceitar os trade-offs do outro.

A edição da comunidade priorizaria **atualizações sem atrito**. O usuário instala o pacote uma vez, a chave mestra é importada, e todo pacote seguinte — incluindo correções de segurança, releases pontuais e mudanças de versão — é verificado silenciosamente, sem qualquer intervenção. Não haveria a tarefa de "renovar a chave todo ano" nem um momento preso ao calendário em que um host sem supervisão passa de repente a falhar nas verificações de assinatura.

A edição anual priorizaria a **auditabilidade estrita ano a ano**. Uma equipe do setor financeiro ou público precisa poder afirmar que "tudo o que implantamos em 2026 foi assinado pela chave de isolamento de 2026, e essa chave nunca assinou nada de 2025 nem de 2027". O custo é uma rotação de chave por ano; o benefício é uma trilha de auditoria limpa por ano.

## "Sem expiração" criptograficamente, "anual" operacionalmente

A parte mais contraintuitiva do projeto é a expiração da chave anual: ela **não teria** nenhuma. Criptograficamente, a chave privada seria configurada para nunca expirar. Operacionalmente, seria tratada como se expirasse — a chave privada `key-2026` só assina artefatos de 2026 e, na virada do ano, a metade privada é "selada" (tornada inutilizável para novas assinaturas) e a `key-2027` assume.

Duas forças concorrentes motivam isso:

### A higiene criptográfica pede uma expiração rígida

A prática padrão do GPG é definir uma data de expiração na chave para que, no pior caso de comprometimento, o dano fique limitado no tempo. Depois da expiração, mesmo um atacante de posse da chave privada não consegue forjar assinaturas que os clientes aceitem (supondo que o cliente verifique a expiração).

### A operação detesta expiração rígida em produção

Em um ambiente corporativo, uma expiração rígida cria um limite rígido de SLA. No momento em que a chave expira, todo host com um artefato assinado por ela passa a falhar no `gpg --verify` durante as varreduras de segurança de rotina — até hosts no meio de uma atualização, no meio de um rollback ou simplesmente sem supervisão. Um alerta de "chave expirada" às 2h da manhã de um domingo, em um ambiente de produção sem supervisão, é um incidente de plantão esperando para acontecer e uma disputa por créditos de serviço esperando para ser aberta.

### O meio-termo em consideração

O projeto escolhe o melhor dos dois: **sem expiração criptográfica, com isolamento operacional estrito**. A chave privada `key-2026` nunca expiraria tecnicamente; clientes com artefatos instalados que atravessam a virada 2026 → 2027 continuariam verificando ambos. Mas a metade privada é fisicamente selada no fim do ano, de modo que não possa assinar nada novo, e uma nova `key-2027` assume os artefatos de 2027. Toda trilha de auditoria anual permanece limpa, porque nenhum artefato é assinado pelas duas chaves.

Os consumidores verificariam artefatos que atravessam a rotação sem nunca topar com um erro de "chave expirada", enquanto todo log de auditoria anual deixa inequívoco qual chave assinou o quê.

## Por que não 398 / 397 / 380 dias

Esses números — especialmente 398 — estão ligados ao ecossistema da Web PKI (certificados SSL/TLS). O CA/Browser Forum reduziu a validade dos certificados TLS públicos, ao longo de 2026, para menos de 200 dias. A assinatura de código é um ecossistema separado e não está sujeita a esse cronograma, mas reutilizar o antigo número 398 em um contexto de assinatura de código parece um copiar e colar do padrão errado. Um revisor de segurança atento trataria a avaliação geral de postura como "a equipe não entende quais padrões se aplicam a quê".

Um limite limpo por ano civil (`365 days` em termos de negócio, "sem expiração" criptograficamente) soa deliberado e intencional. Ele também se alinha à forma como as equipes de compras dos setores financeiro / público já estruturam seus ciclos anuais de auditoria — a rotação técnica coincide com o ano fiscal, o que a torna explicável a partes interessadas não técnicas.

## Chaves antigas continuam disponíveis após a rotação

Se a automação de um consumidor remover a chave anual antiga na virada do ano, todo host com um artefato antigo instalado começará a falhar nas próprias varreduras diárias de assinatura ("signed-by-key unknown"), e uma varredura de segurança rotineira vira uma indisponibilidade em produção.

A posição neutra do projeto: o repositório publica tanto a chave atual (em `keyring/`) quanto todas as chaves anuais históricas (em `keyring/archive/`). Os consumidores podem verificar artefatos que atravessam a rotação sem nunca topar com um erro de "chave ausente". Essa é a autonomia que deixamos ao usuário — o papel da equipe termina em "disponibilizar os bytes"; o operador decide a política local.

Se um determinado regime de conformidade exigir a eventual remoção de chaves históricas, essa é uma decisão do operador em seus próprios hosts — a equipe não toma posição sobre isso. A conta da "incompatibilidade com a sua conformidade" é do operador que fez a escolha.

## Ciclo de reempacotamento / nova assinatura (em consideração)

Um cliente corporativo em 2027 quer instalar um artefato da época de 2025. A assinatura original do artefato foi feita pela `key-2025`, que o cliente pode ou não ter importado. Mesmo que a tenha, talvez queira o artefato reassinado com a `key-2027`, para que o log de auditoria de 2027 fique limpo.

O projeto atende a isso com um **ciclo de reempacotamento / nova assinatura**: um artefato antigo pode ser reassinado com a chave do ano corrente sem recompilar nem modificar o binário upstream. O workflow de CI executaria `rpmsign --addsign` sobre o asset de release existente para gravar um novo cabeçalho de assinatura; os bytes dentro do pacote permanecem inalterados. O pacote reassinado seria publicado como um novo artefato, e as duas versões (a original assinada pela key-2025 e a reassinada pela key-2027) permanecem no histórico de releases.

### Nova assinatura sob demanda

Os builds antigos reassinados seriam hospedados publicamente ao lado das versões com assinatura original, para que os consumidores escolham a que corresponde às chaves que importaram.

A equipe não reassinaria proativamente todos os artefatos históricos a cada ciclo de release. Qualquer pessoa pode verificar qualquer artefato histórico com a chave histórica correspondente em `keyring/archive/` — esse é o padrão do GPG e não exige nenhuma ação da equipe. Clientes que quiserem que a equipe assuma o trabalho de reassinatura podem solicitar a nova assinatura de artefatos específicos pelos canais de suporte; se e com que rapidez uma determinada reassinatura acontece depende da relação de manutenção com o cliente.

## Como isso *seria* mapeado no `index.tsv` (ilustrativo)

O projeto de duas chaves existiria inteiramente no manifesto do repositório. **A tabela a seguir é apenas ilustrativa — nenhuma dessas linhas existe no `index.tsv` hoje.** Ela serve para mostrar como ficaria o esquema se a equipe adotasse o projeto:

```tsv
handle          uid              fingerprint    created     purpose
official        <uid>            <fingerprint>  <date>      release-signing,package-signing
key-2026        <uid>            <fingerprint>  <date>      package-signing-yearly
key-2027        <uid>            <fingerprint>  <date>      package-signing-yearly
```

Nesse projeto, a `key-2025` e as de anos anteriores passariam para `keyring/archive/` após a rotação.

Um consumidor que queira verificar `x-cmd-annual-2026.rpm`:

```sh
# Pull the 2026 annual key directly
curl -fsSL https://raw.githubusercontent.com/x-cmd/gpg/main/keyring/key-2026.asc \
  | gpg --import

# Confirm the fingerprint matches index.tsv
awk -F'\t' '$1=="key-2026" { print $3 }' index.tsv

# Verify the package
rpm -K x-cmd-annual-2026.rpm
```

Um consumidor que queira verificar tanto `x-cmd.rpm` (comunidade) quanto `x-cmd-annual-2026.rpm` (conformidade):

```sh
# Pull both keys via the aggregate
curl -fsSL https://raw.githubusercontent.com/x-cmd/gpg/main/keyring/keyring.asc \
  | gpg --import

# Verify both packages
rpm -K x-cmd.rpm
rpm -K x-cmd-annual-2026.rpm
```

## O que ler a seguir

- [5. Como verificar uma chave](./1-what-is-gpg-and-how-do-i-use-it.en.md) — a receita em três passos: baixar → importar → comparar, com destaque para as armadilhas da chave parecida e do cache de CDN.
- [6. Três formas de consumir o chaveiro](./1-what-is-gpg-and-how-do-i-use-it.en.md) — curl direto, `x gpg` e o redirecionamento do x-cmd.com via GitHub Pages.
- [7. Como assinar um RPM com GPG](./2-publishing-your-own-gpg-keyring.md) — o tutorial prático de `rpmsign` que o ciclo de reempacotamento / nova assinatura acima usaria no momento do release.
