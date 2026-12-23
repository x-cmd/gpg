---
x-title: "Convenções de nomenclatura de UID no GPG"
x-desc: "Uma análise de decisão de design sobre incluir ou não símbolos de marca registrada (™/®) nos User IDs de chaves GPG — quatro dimensões (segurança criptográfica, defesa jurídica, codificação no terminal, cultura da comunidade de código aberto), tabela comparativa de quatro convenções e um padrão recomendado."
x-sidebar: "Convenções de nomenclatura de UID no GPG"
x-keywords: "gpg, uid, user id, marca registrada, tm, ®, assinatura de pacotes, cultura de código aberto, codificação no terminal, anti-phishing, defesa da marca, nomenclatura"
x-json-ld:
  '@context': https://schema.org
  '@graph':
    - '@type': TechArticle
      headline: "Convenções de nomenclatura de UID no GPG"
      inLanguage: 'pt-BR'
      about: "Incluir ou não símbolos de marca registrada nos User IDs de chaves GPG"
---

# Convenções de nomenclatura de UID GPG

Uma decisão de projeto que as equipes acabam enfrentando ao publicar uma chave GPG de assinatura de pacotes: incluir ou não um símbolo de marca registrada (`™` ou `®`) no User ID (UID) da chave. O UID é o rótulo legível por humanos que aparece quando os consumidores executam `gpg --list-keys` ou em qualquer interface que exiba metadados de chaves. Ele *não* faz parte do material criptográfico — a impressão digital (fingerprint) e os bits da chave não mudam de forma alguma —, mas afeta o reconhecimento da marca, a renderização no terminal e (em situações adversariais) a clareza jurídica em casos de falsificação de identidade.

Este artigo percorre quatro dimensões que as equipes normalmente avaliam ao escolher uma convenção de UID: segurança criptográfica, defesa jurídica, compatibilidade de codificação em terminais e recepção pela cultura da comunidade open source. Termina com uma tabela comparativa e um padrão recomendado.

## O que é exatamente um UID?

O UID de uma chave GPG é o rótulo `Name (comment) <email>` armazenado no pacote user-id da chave. Ele pode ser editado pelo dono da chave e não participa de nenhuma operação criptográfica — a verificação usa a impressão digital, não o texto do UID. UIDs são metadados de exibição.

Convenções de UID típicas têm esta aparência:

```
Acme Corporation (Official Package Signing Key) <packages@acme.example>
```

A primeira parte (`Acme Corporation`) é o nome da marca. O trecho entre parênteses (`Official Package Signing Key`) é o rótulo de finalidade. A parte entre os sinais de menor e maior (`<packages@acme.example>`) é o e-mail de contato — embora, em chaves de assinatura de pacotes, costume ser uma conta de função, não pessoal.

## Dimensão 1 — segurança criptográfica

**Adicionar o símbolo não muda nada na segurança.**

`dnf` / `rpm` / `gpg --verify` validam assinaturas com base na relação matemática entre a chave pública e a privada, não na string do UID. Quer o UID diga `Acme`, `Acme®`, `Acme™` ou `Acme (TM)`, os bytes assinados e verificados são os mesmos. O símbolo é metadado; não tem influência sobre a validade da assinatura, a impressão digital da chave ou o estabelecimento de confiança.

A defesa real contra substituição maliciosa é a combinação de:

- chave privada mantida fora de infraestrutura acessível publicamente
- chave pública entregue via HTTPS a partir de um domínio controlado pela equipe
- impressão digital fixada pelos consumidores com base em uma referência independente

O texto do UID é irrelevante para tudo isso.

## Dimensão 2 — defesa jurídica / anti-phishing

O argumento jurídico a favor de adicionar `™`/`®` é, em linhas gerais: se processarem um impostor por violação de marca, a presença do símbolo nas chaves *da própria* equipe dificulta que o impostor alegue "não sabíamos que era uma marca" ou "só usamos a palavra comum". O argumento tem força em algumas jurisdições e é fraco em outras.

**A favor (com o símbolo):**

- Um impostor que copie o `Acme` *simples* pode alegar de forma plausível que "é um termo técnico genérico, não uma marca". Adicionar `™` ou `®` torna a reivindicação de marca evidente e reduz a margem de argumentação do impostor.
- Se o impostor copiar também a forma *com símbolo* (`Acme™`), isso é prova clara de falsificação intencional — e a marca explícita pode ajudar os tribunais a reconhecer violação dolosa, o que pode aumentar a indenização.

**Contra (sem o símbolo):**

- A proteção de marca costuma se apoiar no certificado de registro, não na presença do símbolo em metadados GPG. A maioria das jurisdições não exige o caractere `™`/`®` em todo artefato público para fazer valer a marca.
- O argumento jurídico pressupõe um processo em andamento; nos 99% dos casos em que não há processo, o símbolo não oferece nenhuma proteção prática.

**Veredito:** o símbolo ajuda *marginalmente* em cenários jurídicos adversariais; de qualquer forma, a proteção se apoia no registro da marca e no canal oficial de distribuição. Não dependa do texto do UID como principal defesa contra phishing.

## Dimensão 3 — codificação / exibição no terminal

**`®` é arriscado; `™` geralmente funciona; texto simples é universal.**

`®` (U+00AE) e `™` (U+2122) são Unicode válido, mas seu comportamento em terminais mínimos / não UTF-8 varia:

- Em um locale UTF-8 moderno (`LANG=en_US.UTF-8` ou similar), ambos são renderizados corretamente em qualquer terminal decente.
- Em ambientes mínimos / legados (configurações antigas de PuTTY / SecureCRT, certas distros embarcadas, imagens base alpine, logs de CI que removem UTF-8), `®` tem muito mais chance de aparecer como um glifo de substituição (`Acme?`, `Acme\xAE` etc.) do que `™`. Isso acontece porque `®` fica no bloco Latin-1 Supplement (0x00A0–0x00FF) e algumas code pages legadas tratam os bytes 0xA0–0xFF como caracteres de controle; `™` fica em um bloco exclusivo do Unicode e tende a ser renderizado de forma consistente desde que o locale seja Unicode.
- `(TM)` (os sete caracteres ASCII literais) é renderizado de forma idêntica em qualquer lugar — é texto simples.

A corrupção na exibição não quebra a verificação (`gpg --verify` trabalha com bytes, não com glifos), mas prejudica bastante a *aparência profissional* do UID quando um usuário lista a chave em um terminal mal configurado — justamente no momento em que a impressão sobre a marca está sendo formada.

**Veredito:** se algum símbolo for usado, `(TM)` (ASCII puro) é o mais seguro. `®` e até `™` são tecnicamente adequados em sistemas modernos, mas trazem um risco real de parecerem quebrados na cauda longa de ambientes legados / mínimos.

## Dimensão 4 — cultura da comunidade open source

Esta dimensão é real, ainda que mais subjetiva que as outras.

Os UIDs de chaves GPG na infraestrutura open source costumam ser lidos como *rótulos de identidade*, não como *vitrines de marketing*. O padrão histórico, observável em Red Hat, SUSE, Canonical, Debian e similares: UIDs limpos e descritivos, sem o enfeite de `™`/`®`. Por exemplo:

- Red Hat: `Red Hat, Inc. (release key 2) <security@redhat.com>`
- SUSE: `SUSE Linux Enterprise Server 12 ...`
- Canonical (Ubuntu): `Ubuntu Archive Automatic Signing Key <ftpmaster@ubuntu.com>`

Essas organizações têm registros de marca válidos, mas mantêm seus UIDs GPG puramente descritivos. Elas fazem a defesa da marca no aviso de marca registrada no rodapé da página web e no domínio oficial — não nos metadados GPG.

Na prática, isso importa porque, quando um usuário executa `sudo rpm --import` e o terminal mostra uma chave com um `®` ou `™` gritante, a impressão *é* diferente da causada por um rótulo limpo. Alguns usuários — especialmente a cauda longa de operadores que trabalham em ambientes de baixa confiança e foram condicionados a desconfiar de tudo que pareça autopromoção agressiva — acham incômoda a forma carregada de símbolos. Não é um efeito grande, mas é real.

## Comparação das quatro convenções

| Convenção                               | Exemplo de UID                                             | Compat. | Jurídico | Comunidade | Veredito |
| ---                                     | ---                                                        | ---    | ---   | ---       | ---   |
| **1. Com símbolo (`®`)**                | `Acme® (Official Package Signing Key) <…>`                 | ⚠️    | ✓✓    | –         | Evitar — o risco de codificação supera o ganho jurídico |
| **2. Com símbolo (`™`)**                | `Acme™ (Official Package Signing Key) <…>`                 | ⚠️    | ✓✓    | –         | Aceitável, mas desnecessário |
| **3. `(TM)` em texto simples**          | `Acme (TM) (Official Package Signing Key) <…>`             | ✓✓    | ✓     | ≈         | Aceitável se o ganho jurídico for requisito obrigatório |
| **4. Texto simples (padrão recomendado)** | `Acme (Official Package Signing Key) <packages@acme.example>` | ✓✓    | ≈     | ✓✓        | Recomendado |

Notas sobre as colunas:

- **Compat.** = confiabilidade de renderização em terminais mínimos / não UTF-8. `✓✓` = funciona em qualquer lugar; `⚠️` = risco real na cauda longa de ambientes legados / mínimos.
- **Jurídico** = valor marginal como evidência anti-phishing em um eventual processo. `≈` não significa zero (a proteção da marca se apoia no registro e no canal oficial); significa que o texto do UID não faz, por si só, um trabalho jurídico relevante.
- **Comunidade** = recepção subjetiva da comunidade open source à primeira vista.

## Padrão recomendado

Adote a convenção 4 — UID limpo e descritivo, sem símbolo:

```
Acme (Official Package Signing Key) <packages@acme.example>
```

Leve a defesa da marca para os lugares certos:

- **`TRADEMARK.md`** no repositório do projeto (e no site da equipe) — um aviso explícito "Acme is a trademark of …", com referência ao certificado de registro. É o local padrão em que a comunidade open source espera encontrar avisos de marca.
- **Rodapé do site da equipe** — o mesmo aviso, visível em todas as páginas em que a chave é mencionada.
- **Fixação da impressão digital** — ensine os consumidores a verificar a impressão digital com base em uma referência independente, não a reconhecer o UID. O UID é um rótulo; a impressão digital é a âncora de confiança.

Essa combinação segue o que fazem Red Hat, SUSE, Canonical e Debian e coloca a defesa da marca onde ela realmente tem efeito jurídico e operacional.

## Quando fugir do padrão

Equipes com um problema adversarial *específico* de marca — um concorrente identificado publicando chaves parecidas por aí, campanhas de phishing ativas contra a marca da equipe — podem razoavelmente escolher a convenção 3 (`(TM)` em texto simples). O risco de codificação é zero e o ganho marginal de clareza jurídica é real, ainda que pequeno. As convenções 1 e 2 são difíceis de recomendar — o risco de codificação é real e o ganho jurídico não é grande o bastante para compensá-lo.

## Onde ler a seguir

- [1. O que é GPG e como eu o uso?](./1-what-is-gpg-and-how-do-i-use-it.en.md) — a perspectiva do usuário final; a impressão digital como âncora de confiança.
- [3. Estratégia de chave anual](./3-annual-key-strategy-explained.en.md) — os trade-offs da rotação de chaves no longo prazo.
- [`CONTRIBUTING.md`](../CONTRIBUTING.md) — como uma chave é publicada depois que você escolhe uma convenção de UID.
