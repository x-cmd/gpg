---
x-title: "x-cmd/gpg — przegląd"
x-desc: "Publiczny keyring GPG zespołu x-cmd — jednostronicowe podsumowanie z odnośnikami do poniższych artykułów szczegółowych."
x-sidebar: "Przegląd x-cmd/gpg"
x-keywords: "x-cmd, gpg, klucz publiczny, kotwica zaufania, łańcuch dostaw, weryfikacja podpisu, keyring"
x-json-ld:
  '@context': https://schema.org
  '@graph':
    - '@type': TechArticle
      headline: "x-cmd/gpg — keyring zespołu"
      inLanguage: 'pl'
      about: "Keyring GPG zespołu x-cmd"
---

# x-cmd/gpg — pęk kluczy zespołu

> Kanoniczna, jedyna wiarygodna lista kluczy publicznych GPG głównego zespołu x-cmd. **Pobieraj bezpośrednio z tego repozytorium** — każdy bajt serwowany z jakiejkolwiek innej domeny jest niezaufany. Klauzulę o redystrybucji przez proxy i uzasadnienie trust anchor znajdziesz w [`LICENSE`](../LICENSE).

Ta strona to jednostronicowe podsumowanie. Poniższe artykuły zgłębiają *dlaczego* i *jak* — czym jest trust anchor GPG, jak publikowany jest pęk kluczy, jak czytać `index.tsv`, dlaczego zespół publikuje zarówno klucz społecznościowy, jak i roczny klucz enterprise, jak zweryfikować odcisk klucza oraz trzy sposoby pobierania tych bajtów.

## Aktualne klucze

| Handle | UID | Odcisk klucza | Utworzono | Przeznaczenie |
| --- | --- | --- | --- | --- |
| _(nie opublikowano jeszcze żadnych kluczy — zobacz_ [`CONTRIBUTING.md`](../CONTRIBUTING.md)_)_ | | | | |

Aktualna tabela jest generowana na nowo z [`index.tsv`](../index.tsv) przy każdym commicie wydania tworzonym przez zespół. Przypinaj się do **odcisku klucza**, nie do handle — handle mogą być użyte ponownie po rotacjach, odciski nie.

## Dwa publikowane klucze na zespół (FAQ Q4) — *projekt kandydujący*

Rozważany przez zespół x-cmd model kluczy dla łańcucha dostaw zakłada publikowanie dwóch kluczy podpisujących o różnych rolach operacyjnych. **W chwili pisania tego tekstu w `index.tsv` nie ma takich kluczy** — ta sekcja opisuje projekt *kandydujący*, a nie stan obecny.

- **Klucz społecznościowy** — podpisywałby standardowy pakiet społecznościowy (`x-cmd.rpm` / `x-cmd.deb`). Jeden import i weryfikuje się każda kolejna aktualizacja.
- **Klucz roczny (`key-<year>`)** — podpisywałby roczny pakiet zgodności (`x-cmd-annual-<year>.rpm`). Ścisła izolacja rok do roku na potrzeby audytów finansowych i zamówień publicznych.

W tym projekcie oba klucze znajdowałyby się w tym repozytorium w [`keyring/`](../keyring/), zebrane w [`keyring/keyring.asc`](../keyring/keyring.asc). Pełne uzasadnienie — skąd ten podział, dlaczego kryptograficznie „bez wygaśnięcia”, a operacyjnie „roczna rotacja”, cykl przepakowywania i ponownego podpisywania — znajdziesz w [4. Strategia kluczy rocznych — analiza projektowa](./3-annual-key-strategy-explained.en.md).

## Jak korzystać (trzy ścieżki)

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

**Pobieraj bezpośrednio z GitHuba. Nie** kieruj ruchu przez żaden CDN, reverse proxy ani usługę cache — klauzulę o redystrybucji przez proxy znajdziesz w [`LICENSE`](../LICENSE).

## Czytaj dalej

- [1. Dlaczego istnieje x-cmd/gpg](./1-what-is-gpg-and-how-do-i-use-it.en.md) — problem łańcucha dostaw, który rozwiązuje to repozytorium
- [2. Jak publikowany jest pęk kluczy](./2-publishing-your-own-gpg-keyring.md) — wewnętrzny pipeline zespołu od świeżego `gpg --export` do wiersza w `index.tsv`
- [3. Czytanie katalogu kluczy](./1-what-is-gpg-and-how-do-i-use-it.en.md) — każda kolumna `index.tsv`, matematyka odcisku klucza, dlaczego przypinać się do odcisku
- [4. Strategia kluczy rocznych](./3-annual-key-strategy-explained.en.md) — rozszerzona wersja FAQ Q4–Q8
- [5. Weryfikacja klucza](./1-what-is-gpg-and-how-do-i-use-it.en.md) — przepis w trzech krokach: pobierz → zaimportuj → porównaj
- [6. Trzy sposoby pobierania pęku kluczy](./1-what-is-gpg-and-how-do-i-use-it.en.md) — surowy curl, `x gpg` oraz przekierowanie GitHub-Pages-via-x-cmd.com

Dokumentację techniczną (układ plików, schemat, CI) znajdziesz w [`CONTRIBUTING.md`](../CONTRIBUTING.md). Przepisy dla agentów AI i szybkie polecenia są w [`SKILL.md`](../SKILL.md).
