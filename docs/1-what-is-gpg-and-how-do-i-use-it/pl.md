---
x-title: "Jak x-cmd/gpg chroni naszych użytkowników — i jak z tego korzystać"
x-desc: "Jak keyring GPG zespołu x-cmd chroni użytkowników końcowych przed atakami na łańcuch dostaw i jak w praktyce korzystać z tych kluczy — zainstalować podpisany pakiet, zweryfikować wydanie, sprawdzić fingerprint z niezależnym źródłem."
x-sidebar: "Jak x-cmd/gpg chroni naszych użytkowników"
x-keywords: "gpg, czym jest gpg, poradnik gpg, klucz publiczny, klucz prywatny, klucz gpg, podpis gpg, gpg verify, gpg import, x gpg, użytkownik końcowy, łańcuch dostaw, kotwica zaufania"
x-json-ld:
  '@context': https://schema.org
  '@graph':
    - '@type': TechArticle
      headline: "Jak x-cmd/gpg chroni naszych użytkowników — i jak z tego korzystać"
      inLanguage: 'pl'
      about: "Jak x-cmd/gpg chroni użytkowników końcowych i jak mogą oni korzystać z keyringu"
---

# Jak x-cmd/gpg chroni użytkowników — i jak z niego korzystać

Publikując to repozytorium z pękiem kluczy, zespół x-cmd ma zadbać o to, żebyś przy instalacji x-cmd na swojej maszynie miał(a) kryptograficzny dowód, że bajty pochodzą od nas, a nie od oszusta. Ten artykuł pokazuje, *jak Cię chronimy* (jaki jest model zaufania i do czego zobowiązuje się zespół) oraz *jak faktycznie z tego korzystać* (zainstalować podpisany pakiet, zweryfikować wydanie, przypiąć odcisk klucza na podstawie niezależnego źródła).

Artykuł zakłada Linux/macOS z zainstalowanym `gpg` (lub `gpg2`). Większość dystrybucji ma go domyślnie; jeśli Twoja nie, użyj `dnf install gnupg2` / `apt install gnupg2`.

## Jak Cię chronimy

Model zaufania jest celowo mały i jawny. Bezpieczeństwo systemu zapewniają razem trzy rzeczy:

1. **Repozytorium jest kanonicznym źródłem.** To jedyne miejsce, w którym zespół utrzymuje pęk kluczy. Nie prowadzimy osobnego serwera kluczy ani nie dystrybuujemy przez CDN. Każdy bajt kluczy publicznych pochodzi z tego repozytorium.
2. **Odbiorcy pobierają przez HTTPS z kontrolowanej przez nas domeny.** `https://raw.githubusercontent.com/x-cmd/gpg/...` i `https://x-cmd.com/gpg/...` to jedyne dwa kanały, które zespół popiera. Oba wskazują te same bajty — pierwszy to źródło, drugi to warstwa prezentacji budowana z tego repozytorium w czasie wdrożenia.
3. **Odbiorcy przypinają się do odcisku klucza na podstawie niezależnego źródła.** Sam import klucza nie wystarczy — bajty mogą być błędne. Odcisk musi zgadzać się z *niezależnym* źródłem (Twoją własną wiedzą z innego kanału, odniesieniem w `index.tsv`, stroną zespołu). Potrójne porównanie — lokalny pęk kluczy, `index.tsv` i strona zespołu — to krok, na którym wszystko się opiera.

Jak zobowiązania zespołu wyglądają w praktyce:

- **Tylko zespół może zmieniać `keyring/` i `index.tsv`.** Zewnętrzne pull requesty są zamykane bez merge. To zasada bezpieczeństwa łańcucha dostaw, a nie kwestia uprzejmości — PR podmieniający prawdziwy odcisk na łudząco podobny to atak, nie wkład w projekt.
- **Za rotację kluczy odpowiada zespół.** Gdy klucz wygasa lub jest rotowany, zespół publikuje nowy klucz w tym repozytorium i aktualizuje `index.tsv`. Stary klucz pozostaje dostępny w `keyring/archive/`, więc historyczne weryfikacje nadal przechodzą.
- **Udokumentowane prostym językiem, bez marketingu.** Dokumentacja wyjaśnia, co robimy i dlaczego. Jeśli znajdziesz lukę lub coś, co moglibyśmy robić lepiej, otwórz issue — cenimy takie uwagi.

Czego *nie* robimy:

- **Nie wysyłamy kluczy na keys.openpgpg.org ani keyserver.ubuntu.com.** Klucze są dystrybuowane przez to repozytorium. Jeśli znajdziesz nasz klucz na publicznym serwerze kluczy, umieścił go tam ktoś inny.
- **Nie autoryzujemy żadnych zewnętrznych mirrorów ani proxy CDN.** Pobieraj bezpośrednio z `raw.githubusercontent.com` lub `x-cmd.com`. Klauzulę o redystrybucji przez proxy znajdziesz w stopce LICENSE.
- **Nie rozstrzygamy, czy warto trzymać stare klucze na Twoim hoście.** To decyzja po stronie użytkownika; filozofię opisuje [5. Sigstore, Cosign i podwójne podpisywanie](./5-sigstore-cosign-and-double-signing.en.md).

## Czym jest GPG, w skrócie

**GPG** (GNU Privacy Guard) to program szyfrujący o otwartym kodzie, implementujący standard **OpenPGP**. Wykonuje operacje kryptograficzne: szyfruje, deszyfruje, generuje i weryfikuje podpisy. To program.

**Klucz GPG** to dane uwierzytelniające, na których ten program operuje — para kluczy złożona z **klucza publicznego** (można go bezpiecznie udostępniać) i **klucza prywatnego** (musi pozostać tajny). Klucz publiczny weryfikuje podpisy złożone pasującym kluczem prywatnym; to klucz prywatny podpisuje.

Jeśli masz zapamiętać z tego artykułu jedną rzecz, niech będzie to ta: **odcisk klucza to kryptograficzna tożsamość klucza**. To 40-znakowy ciąg szesnastkowy (np. `4E1C1B9E5C5F0A2D7B3C...`), który widzisz po uruchomieniu `gpg --list-keys --fingerprint`. Dwa klucze o tym samym odcisku są z definicji tym samym kluczem — nie ma innego źródła tożsamości. Przypinając właściwy odcisk, przypinasz właściwy klucz.

## Typowe scenariusze użytkownika końcowego

### Scenariusz 1: instalacja podpisanego pakietu

Większość menedżerów pakietów w Linuksie (`dnf`, `apt`, `zypper`, `pacman`) automatycznie weryfikuje podpisy GPG. Typowy przebieg:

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

Jeśli pominiesz import, menedżer pakietów odmówi instalacji albo ostrzeże o niezaufanym podpisie. Tak ma być — niepodpisane pakiety to ryzyko dla łańcucha dostaw.

### Scenariusz 2: ręczna weryfikacja pobranego artefaktu

Tarballe, wydania źródłowe i wszelkie artefakty, którymi nie zarządza menedżer pakietów, weryfikuj ręcznie:

```sh
# Pull the team's keyring and import it
curl -fsSL https://raw.githubusercontent.com/x-cmd/gpg/main/keyring/keyring.asc \
  | gpg --import

# Verify the signature
gpg --verify x-cmd-1.2.3.tar.gz.asc x-cmd-1.2.3.tar.gz

# Output should end with "Good signature from ..."
```

Jeśli wynik zawiera `BAD signature`, **zatrzymaj się i zbadaj sprawę, zanim zaufasz plikowi**. Bajty nie zgadzają się z tym, co podpisał zespół.

### Scenariusz 3: potwierdzenie, że odcisk klucza zgadza się z niezależnym źródłem

Sam import klucza nie wystarczy — musisz też potwierdzić, że odcisk zgadza się z tym, co podaje niezależne źródło. Repozytorium x-cmd publikuje odcisk klucza zespołu w [`index.tsv`](../index.tsv); porównaj po imporcie:

```sh
# After `gpg --import`, list the fingerprint
gpg --list-keys --with-colons x-cmd \
  | awk -F: '/^fpr:/{print $10}'
# Compare to the fingerprint in index.tsv
curl -fsSL https://raw.githubusercontent.com/x-cmd/gpg/main/index.tsv \
  | awk -F'\t' 'NR > 1 {print $3}'
```

Jeśli się zgadzają, masz dokładnie te bajty, które opublikował zespół. Jeśli nie, **zatrzymaj się** — być może pobrałeś(-aś) plik z innego źródła, niż sądzisz.

### Scenariusz 4: moduł powłoki `x gpg`

Jeśli masz zainstalowane `x` (framework powłoki x-cmd), moduł `x gpg` opakowuje ręczny przebieg, dodając cache i sprawdzanie odcisku klucza:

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

`x gpg` znajduje się w `mod/gpg/` w `x-cmd/x-cmd` — jest na tyle mały, że możesz go w całości przeaudytować, jeśli chcesz zweryfikować samo narzędzie.

## Trzy sposoby pobrania pęku kluczy

Bajty pęku kluczy zespołu można pobrać trzema oficjalnymi ścieżkami. Wszystkie serwują te same bajty.

**Ścieżka 1 — bezpośredni curl z GitHuba.** Najszybsza, bez zależności, działa wszędzie.

```sh
curl -fsSL https://raw.githubusercontent.com/x-cmd/gpg/main/keyring/keyring.asc \
  | gpg --import
```

**Ścieżka 2 — moduł powłoki `x gpg`.** Dodaje cache i sprawdzanie odcisku klucza.

```sh
x gpg import
```

**Ścieżka 3 — `https://x-cmd.com/gpg/`.** Warstwa prezentacji z krótkimi URL-ami, budowana z tego repozytorium GitHub w czasie wdrożenia. Wygodna, gdy chcesz użyć krótkiego URL, np. `rpm --import https://x-cmd.com`.

```sh
sudo rpm --import https://x-cmd.com
```

**Nie** kieruj ruchu przez żaden zewnętrzny CDN, reverse proxy ani usługę cache (jsdelivr, gcore, statically itp.). Proxy może zwrócić bajty sprzed kilku minut — także sprzed rotacji klucza — a Twoje sprawdzenie odcisku nadal przejdzie na tych nieaktualnych bajtach. Uzasadnienie trust anchor znajdziesz w stopce LICENSE.

## Częste pułapki

### „Public key not found” przy instalacji

W systemowej bazie rpm brakuje klucza publicznego zespołu. Zaimportuj go (Scenariusz 1 powyżej).

### Cache CDN

Najczęstszy sposób na nieświadomy import nieaktualnego klucza. Za każdym razem pobieraj bezpośrednio z GitHuba, bez pośredników.

### Łudząco podobny klucz

Atakujący tworzy klucz z UID identycznym jak u zespołu (to samo imię i nazwisko, ten sam e-mail), ale z innym odciskiem. Uruchamiasz `gpg --search-keys <email>` na publicznym serwerze kluczy, widzisz pasujący UID i importujesz — bez sprawdzenia odcisku. **Nigdy nie szukaj na serwerach kluczy klucza znanego zespołu.** Pobieraj bezpośrednio z tego repozytorium. Przypinaj się do odcisku.

### Ponowne użycie handle

Po rotacji nowy klucz przejmuje ten sam handle. Twoje narzędzia przypięły się do „oficjalnego klucza” — ale ciąg bajtów się zmienił. **Zawsze przypinaj się do odcisku klucza, nie do handle.**

### Krótki identyfikator klucza

Niektóre przepisy przypinają się do 32-bitowego krótkiego ID klucza (`0xDEADBEEF`). Obcięcie 160 bitów do 32 bitów da się w praktyce odwrócić — atakujący może skonstruować klucz, którego skrócone ID pasuje do celu. Nie używaj krótkiego ID do przypinania. **Zawsze używaj pełnego, 40-znakowego odcisku klucza.**

## Zaufanie przy pierwszym użyciu

Jeśli nie możesz sięgnąć do niezależnego źródła prawdy (np. nie masz dostępu do `x-cmd.com` ani możliwości porównania z `index.tsv`), pozostaje Ci „ufać bajtom, które serwuje GitHub”. W większości zastosowań konsumenckich to wystarcza — certyfikat GitHuba wiąże `https://your.tld` z urzędem certyfikacji GitHuba, który jest w magazynie zaufanych certyfikatów Twojego systemu.

Jeśli Twój model zagrożeń obejmuje „GitHub serwuje niewłaściwe bajty”, potrzebujesz weryfikacji innym kanałem — zwykle podpisanej wiadomości z innych kanałów zespołu, potwierdzającej nowy odcisk klucza. Zespół publikuje takie wiadomości przy zmianach kluczy.

## Co czytać dalej

- [3. Strategia kluczy rocznych](./3-annual-key-strategy-explained.en.md) — długoterminowa strategia rotacji kluczy GPG w zespole (główny klucz społecznościowy + roczny klucz izolacyjny).
- [4. Konwencje nazewnictwa UID w GPG](./4-gpg-uid-naming-conventions.en.md) — ™/® w UID, odcisk klucza jako kotwica.
- [5. Sigstore, Cosign i podwójne podpisywanie](./5-sigstore-cosign-and-double-signing.en.md) — nowoczesna alternatywa dla chmurowych łańcuchów dostaw i argumenty za podpisywaniem obiema metodami.
