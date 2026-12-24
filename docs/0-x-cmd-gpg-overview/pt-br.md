---
x-title: "x-cmd/gpg — visão geral"
x-desc: "O keyring público GPG da equipe x-cmd — resumo de uma página com links para os artigos aprofundados abaixo."
x-sidebar: "Visão geral do x-cmd/gpg"
x-keywords: "x-cmd, gpg, chave pública, âncora de confiança, cadeia de suprimentos, verificação de assinatura, keyring"
x-json-ld:
  '@context': https://schema.org
  '@graph':
    - '@type': TechArticle
      headline: "x-cmd/gpg — o keyring da equipe"
      inLanguage: 'pt-BR'
      about: "Keyring GPG da equipe x-cmd"
---

# x-cmd/gpg — o chaveiro da equipe

> A lista canônica e única fonte da verdade das chaves públicas GPG da equipe principal do x-cmd. **Baixe diretamente deste repositório** — todo byte servido por qualquer outro domínio não é confiável. Veja em [`LICENSE`](../LICENSE) a cláusula sobre redistribuição por proxy e a justificativa da âncora de confiança.

Esta página é o resumo de uma página. Os artigos abaixo aprofundam o *porquê* e o *como* — o que é uma âncora de confiança GPG, como o chaveiro é publicado, como ler o `index.tsv`, por que a equipe publica tanto uma chave da comunidade quanto uma chave corporativa anual, como verificar uma impressão digital (fingerprint) e as três formas de consumir os bytes.

## As chaves atuais

| Handle | UID | Impressão digital | Criada em | Finalidade |
| --- | --- | --- | --- | --- |
| _(nenhuma chave publicada ainda — veja_ [`CONTRIBUTING.md`](../CONTRIBUTING.md)_)_ | | | | |

A tabela atualizada é regenerada a partir do [`index.tsv`](../index.tsv) pela equipe em cada commit de release. Fixe a **impressão digital**, não o handle — handles podem ser reutilizados entre rotações; impressões digitais, não.

## Duas chaves publicadas por equipe (FAQ Q4) — *projeto candidato*

Um projeto de chaves para a cadeia de suprimentos que a equipe x-cmd está avaliando publica duas chaves de assinatura, cada uma com um papel operacional diferente. **Até o momento, essas chaves não existem no `index.tsv`** — esta seção descreve um projeto *candidato*, não o estado atual.

- **Chave da comunidade** — assinaria o pacote padrão da comunidade (`x-cmd.rpm` / `x-cmd.deb`). Uma única importação, e todas as atualizações futuras são verificadas.
- **Chave anual (`key-<year>`)** — assinaria o pacote de conformidade de cada ano (`x-cmd-annual-<year>.rpm`). Isolamento estrito ano a ano para auditorias de compras dos setores financeiro / público.

Nesse projeto candidato, as duas chaves ficariam neste repositório em [`keyring/`](../keyring/), agregadas em [`keyring/keyring.asc`](../keyring/keyring.asc). A justificativa completa — por que essa divisão, por que "sem expiração" criptograficamente, mas "rotação anual" operacionalmente, o ciclo de reempacotamento / nova assinatura — está em [4. Estratégia de chave anual — exploração do projeto](./3-annual-key-strategy-explained.en.md).

## Como consumir (três caminhos)

```sh
# 1. Direct fetch — pull keyring.asc straight from GitHub
curl -fsSL https://raw.githubusercontent.com/x-cmd/gpg/main/keyring/keyring.asc \
  | gpg --import

# 2. One key at a time
curl -fsSL https://raw.githubusercontent.com/x-cmd/gpg/main/keyring/<handle>.asc \
  | gpg --import

# 3. x gpg shell module (auto-caching + fingerprint cross-check)
x gpg import
x gpg info <handle>
x gpg verify <sig> <file>
```

**Baixe diretamente do GitHub. Não** passe por nenhuma CDN, proxy reverso ou serviço de cache — veja em [`LICENSE`](../LICENSE) a cláusula sobre redistribuição por proxy.

## Leia a seguir

- [1. Por que o x-cmd/gpg existe](./1-what-is-gpg-and-how-do-i-use-it.en.md) — o problema de cadeia de suprimentos que este repositório resolve
- [2. Como o chaveiro é publicado](./2-publishing-your-own-gpg-keyring.md) — o pipeline interno da equipe, de um `gpg --export` recém-feito até uma linha no `index.tsv`
- [3. Como ler o catálogo de chaves](./1-what-is-gpg-and-how-do-i-use-it.en.md) — cada coluna do `index.tsv`, o cálculo da impressão digital, por que fixar a impressão digital
- [4. Estratégia de chave anual explicada](./3-annual-key-strategy-explained.en.md) — a versão longa das perguntas Q4–Q8 da FAQ
- [5. Como verificar uma chave](./1-what-is-gpg-and-how-do-i-use-it.en.md) — a receita em três passos: baixar → importar → comparar
- [6. Três formas de consumir o chaveiro](./1-what-is-gpg-and-how-do-i-use-it.en.md) — curl direto, `x gpg` e o redirecionamento do x-cmd.com via GitHub Pages

Para a referência técnica (layout de arquivos, esquema, CI), veja [`CONTRIBUTING.md`](../CONTRIBUTING.md). Para receitas para agentes de IA e linha de comando rápida, veja [`SKILL.md`](../SKILL.md).
