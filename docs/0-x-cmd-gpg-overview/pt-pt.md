---
x-title: "x-cmd/gpg — visão geral"
x-desc: "O keyring GPG público da equipa x-cmd — resumo numa página com ligações para os artigos aprofundados abaixo."
x-sidebar: "Visão geral do x-cmd/gpg"
x-keywords: "x-cmd, gpg, chave pública, âncora de confiança, cadeia de fornecimento, verificação de assinatura, keyring"
x-json-ld:
  '@context': https://schema.org
  '@graph':
    - '@type': TechArticle
      headline: "x-cmd/gpg — o keyring da equipa"
      inLanguage: 'pt-PT'
      about: "Keyring GPG da equipa x-cmd"
---

# x-cmd/gpg — o porta-chaves da equipa

> A lista canónica e única fonte de verdade das chaves públicas GPG da equipa principal do x-cmd. **Obtenha diretamente deste repositório** — qualquer byte servido a partir de outro domínio não é de confiança. Consulte a [`LICENSE`](../LICENSE) para a cláusula de redistribuição por proxy e a justificação da âncora de confiança.

Esta página é o resumo de uma página. Os artigos abaixo aprofundam o *porquê* e o *como* — o que é uma âncora de confiança GPG, como é publicado o porta-chaves, como ler o `index.tsv`, porque é que a equipa publica uma chave comunitária e uma chave empresarial anual, como verificar uma impressão digital (fingerprint) e as três formas de consumir os bytes.

## As chaves atuais

| Handle | UID | Impressão digital | Criada | Finalidade |
| --- | --- | --- | --- | --- |
| _(ainda não há chaves publicadas — consulte_ [`CONTRIBUTING.md`](../CONTRIBUTING.md)_)_ | | | | |

A tabela atualizada é regenerada pela equipa a partir do [`index.tsv`](../index.tsv) em cada commit de lançamento. Fixe a **impressão digital**, não o handle — os handles podem ser reutilizados entre rotações; as impressões digitais não.

## Duas chaves publicadas por equipa (FAQ Q4) — *desenho candidato*

Um desenho de chaves para a cadeia de fornecimento, que a equipa x-cmd está a considerar, publica duas chaves de assinatura, cada uma com um papel operacional diferente. **À data em que isto é escrito, não existem tais chaves no `index.tsv`** — esta secção descreve um desenho *candidato*, não o estado atual.

- **Chave comunitária** — assinaria o pacote comunitário padrão (`x-cmd.rpm` / `x-cmd.deb`). Uma única importação, e todas as atualizações futuras são verificadas.
- **Chave anual (`key-<year>`)** — assinaria o pacote de conformidade de cada ano (`x-cmd-annual-<year>.rpm`). Isolamento estrito entre anos para auditorias de aquisições financeiras / governamentais.

Segundo este desenho candidato, ambas as chaves residiriam neste repositório, em [`keyring/`](../keyring/), agregadas em [`keyring/keyring.asc`](../keyring/keyring.asc). A justificação completa — porquê esta divisão, porquê "sem expiração" do ponto de vista criptográfico mas "rotação anual" do ponto de vista operacional, o ciclo de reempacotamento / nova assinatura — encontra-se em [4. Annual key strategy — design exploration](./3-annual-key-strategy-explained.en.md).

## Como consumir (três vias)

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

**Obtenha diretamente do GitHub. Não** encaminhe o pedido através de qualquer CDN, proxy inverso ou serviço de cache — consulte a [`LICENSE`](../LICENSE) para a cláusula de redistribuição por proxy.

## Ler a seguir

- [1. Porque existe o x-cmd/gpg](./1-what-is-gpg-and-how-do-i-use-it.en.md) — o problema da cadeia de fornecimento que este repositório resolve
- [2. Como é publicado o porta-chaves](./2-publishing-your-own-gpg-keyring.md) — o processo interno da equipa, de um `gpg --export` acabado de fazer até uma linha no `index.tsv`
- [3. Ler o catálogo de chaves](./1-what-is-gpg-and-how-do-i-use-it.en.md) — todas as colunas do `index.tsv`, a matemática das impressões digitais, porque se deve fixar a impressão digital
- [4. A estratégia de chaves anuais explicada](./3-annual-key-strategy-explained.en.md) — a versão longa das FAQ Q4–Q8
- [5. Verificar uma chave](./1-what-is-gpg-and-how-do-i-use-it.en.md) — a receita em três passos: transferir → importar → comparar
- [6. Três formas de consumir o porta-chaves](./1-what-is-gpg-and-how-do-i-use-it.en.md) — curl direto, `x gpg` e o redirecionamento GitHub-Pages-via-x-cmd.com

Para a referência técnica (estrutura de ficheiros, esquema, CI), consulte o [`CONTRIBUTING.md`](../CONTRIBUTING.md). Para receitas para agentes de IA e uma linha de comandos rápida, consulte o [`SKILL.md`](../SKILL.md).
