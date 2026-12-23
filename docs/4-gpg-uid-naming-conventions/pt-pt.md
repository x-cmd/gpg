---
x-title: "Convenções de nomes para UID GPG"
x-desc: "Uma análise de decisão de desenho sobre a inclusão ou não de símbolos de marca registada (™/®) nos User IDs de chaves GPG — quatro dimensões (segurança criptográfica, defesa jurídica, codificação no terminal, cultura da comunidade open source), uma tabela comparativa de quatro convenções e uma predefinição recomendada."
x-sidebar: "Convenções de nomes para UID GPG"
x-keywords: "gpg, uid, user id, marca registada, tm, ®, assinatura de pacotes, cultura open source, codificação no terminal, anti-phishing, defesa da marca, nomenclatura"
x-json-ld:
  '@context': https://schema.org
  '@graph':
    - '@type': TechArticle
      headline: "Convenções de nomes para UID GPG"
      inLanguage: 'pt-PT'
      about: "Incluir ou não símbolos de marca registada nos User IDs de chaves GPG"
---

# Convenções de nomenclatura de UID em GPG

Uma decisão de design que as equipas acabam por enfrentar ao publicar uma chave GPG de assinatura de pacotes: incluir ou não um símbolo de marca (`™` ou `®`) no User ID (UID) da chave. O UID é a etiqueta legível que aparece quando os utilizadores executam `gpg --list-keys` ou em qualquer interface que mostre os metadados da chave. *Não* faz parte do material criptográfico (a impressão digital e os bits da chave mantêm-se inalterados em qualquer caso), mas afeta o reconhecimento da marca, a apresentação no terminal e (em situações de confronto) a clareza jurídica em casos de usurpação de identidade.

Este documento percorre quatro dimensões que as equipas costumam ponderar ao escolher uma convenção de UID: segurança criptográfica, defesa jurídica, compatibilidade com a codificação do terminal e receção na cultura da comunidade open source. Termina com uma tabela comparativa e uma predefinição recomendada.

## O que é, afinal, um UID?

O UID de uma chave GPG é a etiqueta `Name (comment) <email>` guardada no pacote user-id da chave. Pode ser editado pelo detentor da chave e não participa em nenhuma operação criptográfica: a verificação usa a impressão digital, não o texto do UID. Os UID são metadados de apresentação.

As convenções típicas de UID têm este aspeto:

```
Acme Corporation (Official Package Signing Key) <packages@acme.example>
```

A primeira parte (`Acme Corporation`) é a marca. A parte entre parênteses (`Official Package Signing Key`) é a etiqueta de finalidade. A parte entre os sinais de menor e maior (`<packages@acme.example>`) é o e-mail de contacto, embora nas chaves de assinatura de pacotes seja muitas vezes uma conta funcional e não uma conta pessoal.

## Dimensão 1: segurança criptográfica

**Acrescentar o símbolo não muda nada na segurança.**

O `dnf` / `rpm` / `gpg --verify` validam as assinaturas com base na relação matemática entre a chave pública e a privada, não na cadeia de texto do UID. Quer o UID diga `Acme`, `Acme®`, `Acme™` ou `Acme (TM)`, os bytes assinados e verificados são os mesmos. O símbolo é um metadado; não tem qualquer influência na validade da assinatura, na impressão digital da chave nem no estabelecimento de confiança.

A verdadeira defesa contra uma substituição maliciosa é a combinação de:

- chave privada mantida fora de infraestruturas acessíveis publicamente
- chave pública disponibilizada por HTTPS a partir de um domínio controlado pela equipa
- impressão digital fixada (pinning) pelos utilizadores com base numa referência independente

O texto do UID é irrelevante para tudo isto.

## Dimensão 2: defesa jurídica / anti-phishing

O argumento jurídico a favor de acrescentar `™`/`®` é, em linhas gerais, este: se a equipa processar um impostor por violação de marca, a presença do símbolo nas chaves *da própria* equipa torna mais difícil ao impostor alegar que "não sabíamos que era uma marca" ou que "só usámos a palavra simples". O argumento tem peso em algumas jurisdições e é fraco noutras.

**A favor (com o símbolo):**

- Um impostor que copie o `Acme` *simples* pode alegar, com alguma plausibilidade, que "é um termo técnico genérico, não uma marca". Acrescentar `™` ou `®` torna evidente a reivindicação da marca e reduz a margem de argumentação do impostor.
- Se o impostor copiar também a forma *com símbolo* (`Acme™`), isso é uma prova clara de usurpação intencional, e a marca explícita pode ajudar os tribunais a concluir que houve violação dolosa, o que pode agravar a indemnização.

**Contra (sem o símbolo):**

- A proteção de uma marca assenta normalmente no certificado de registo, não no facto de o símbolo aparecer nos metadados GPG. A maioria das jurisdições não exige que o carácter `™`/`®` esteja presente em todos os artefactos públicos para fazer valer a marca.
- O argumento jurídico pressupõe um processo em curso; nos 99% de casos em que nenhum processo é instaurado, o símbolo não oferece qualquer proteção prática.

**Veredicto:** o símbolo ajuda *marginalmente* em cenários de litígio; em qualquer caso, a proteção assenta no registo da marca e no canal oficial de distribuição. Não contes com o texto do UID como principal defesa anti-phishing.

## Dimensão 3: codificação e apresentação no terminal

**`®` é arriscado; `™` normalmente não dá problemas; o texto simples é universal.**

`®` (U+00AE) e `™` (U+2122) são Unicode válido, mas o seu comportamento em terminais mínimos ou sem UTF-8 varia:

- Com um locale UTF-8 moderno (`LANG=en_US.UTF-8` ou semelhante), ambos são apresentados corretamente em qualquer terminal decente.
- Em configurações mínimas ou antigas (configurações mais velhas do PuTTY / SecureCRT, certas distros embebidas, imagens base alpine, registos de CI que removem o UTF-8), o `®` tem uma probabilidade muito maior do que o `™` de aparecer como um glifo de substituição (`Acme?`, `Acme\xAE`, etc.). Isto acontece porque o `®` está no bloco Latin-1 Supplement (0x00A0–0x00FF) e algumas páginas de código antigas tratam os bytes 0xA0–0xFF como caracteres de controlo; o `™` está num bloco exclusivo do Unicode e tende a ser apresentado de forma consistente desde que o locale seja Unicode.
- `(TM)` (literalmente, os sete caracteres ASCII) é apresentado de forma idêntica em todo o lado: é texto simples.

A corrupção na apresentação não impede a verificação (o `gpg --verify` trabalha com bytes, não com glifos), mas prejudica seriamente o *aspeto profissional* do UID quando um utilizador lista a chave num terminal mal configurado, precisamente no momento em que se está a formar a impressão sobre a marca.

**Veredicto:** se for usado algum símbolo, `(TM)` (ASCII simples) é o mais seguro. O `®` e mesmo o `™` não têm problemas técnicos em sistemas modernos, mas correm um risco real de parecer avariados na longa cauda de ambientes antigos ou mínimos.

## Dimensão 4: cultura da comunidade open source

Esta dimensão é real, mesmo sendo mais subjetiva do que as outras.

Na infraestrutura open source, os UID das chaves GPG são normalmente lidos como *etiquetas de identidade*, não como *montras de marketing*. O padrão histórico, observável na Red Hat, na SUSE, na Canonical, no Debian e em projetos semelhantes, são UID limpos e descritivos, sem o adorno `™`/`®`. Por exemplo:

- Red Hat: `Red Hat, Inc. (release key 2) <security@redhat.com>`
- SUSE: `SUSE Linux Enterprise Server 12 ...`
- Canonical (Ubuntu): `Ubuntu Archive Automatic Signing Key <ftpmaster@ubuntu.com>`

Estas organizações são titulares de marcas validamente registadas, mas mantêm os seus UID GPG puramente descritivos. Fazem o trabalho de defesa da marca no aviso de marca registada no rodapé da página web e no domínio oficial, não nos metadados GPG.

A razão pela qual isto importa na prática: quando um utilizador executa `sudo rpm --import` e o terminal lhe mostra uma chave com um `®` ou `™` berrante, a impressão *é* diferente da deixada por uma etiqueta limpa. Alguns utilizadores (sobretudo a longa cauda de operadores que trabalham em ambientes de baixa confiança e se habituaram a desconfiar de tudo o que pareça autopromoção agressiva) acham a forma carregada de símbolos desagradável. Não é um efeito enorme, mas é real.

## Comparação das quatro convenções

| Convenção                               | Exemplo de UID                                             | Compat. | Jurídico | Comunidade | Veredicto |
| ---                                     | ---                                                        | ---    | ---   | ---       | ---   |
| **1. Com símbolo (`®`)**                | `Acme® (Official Package Signing Key) <…>`                 | ⚠️    | ✓✓    | –         | Evitar: o risco de codificação supera o ganho jurídico |
| **2. Com símbolo (`™`)**                | `Acme™ (Official Package Signing Key) <…>`                 | ⚠️    | ✓✓    | –         | Aceitável, mas desnecessário |
| **3. `(TM)` em texto simples**          | `Acme (TM) (Official Package Signing Key) <…>`             | ✓✓    | ✓     | ≈         | Aceitável se o ganho jurídico for um requisito obrigatório |
| **4. Texto simples (predefinição recomendada)** | `Acme (Official Package Signing Key) <packages@acme.example>` | ✓✓    | ≈     | ✓✓        | Recomendado |

Notas sobre as colunas:

- **Compat.** = fiabilidade da apresentação em terminais mínimos ou sem UTF-8. `✓✓` = sem problemas em todo o lado; `⚠️` = risco real na longa cauda de ambientes antigos ou mínimos.
- **Jurídico** = valor marginal como prova anti-phishing num eventual processo judicial. `≈` não significa zero (a proteção da marca assenta no registo e no canal oficial); significa que o texto do UID, por si só, não está a fazer um trabalho jurídico relevante.
- **Comunidade** = receção subjetiva da comunidade open source à primeira vista.

## Predefinição recomendada

Adota a convenção 4, um UID limpo e descritivo, sem símbolo:

```
Acme (Official Package Signing Key) <packages@acme.example>
```

Passa a defesa da marca para os sítios certos:

- **`TRADEMARK.md`** no repositório do projeto (e no site da equipa): um aviso explícito "Acme is a trademark of …" com referência ao certificado de registo. É o local habitual onde a comunidade open source espera encontrar avisos de marca.
- **Rodapé do site da equipa**: o mesmo aviso, visível em todas as páginas onde a chave é referida.
- **Fixação da impressão digital**: ensina os utilizadores a verificar a impressão digital com base numa referência independente, e não a reconhecer o UID. O UID é uma etiqueta; a impressão digital é a âncora de confiança.

Esta combinação corresponde ao que fazem a Red Hat, a SUSE, a Canonical e o Debian, e coloca o trabalho de defesa da marca onde ele tem efeito jurídico e operacional real.

## Quando fazer de outra forma

As equipas com um problema de marca *concreto* e hostil (um concorrente identificado a publicar chaves parecidas, campanhas de phishing ativas contra a marca da equipa) podem razoavelmente optar pela convenção 3 (`(TM)` em texto simples). O risco de codificação é nulo e o ganho marginal em clareza jurídica é real, ainda que pequeno. As convenções 1 e 2 são difíceis de recomendar: o risco de codificação é real e o ganho jurídico não é suficientemente grande para o compensar.

## O que ler a seguir

- [1. O que é o GPG e como o uso?](./1-what-is-gpg-and-how-do-i-use-it.en.md): a perspetiva do utilizador final; a impressão digital como âncora de confiança.
- [3. Estratégia anual de chaves](./3-annual-key-strategy-explained.en.md): os compromissos da rotação de chaves a longo prazo.
- [`CONTRIBUTING.md`](../CONTRIBUTING.md): como publicar uma chave depois de escolhida a convenção de UID.
