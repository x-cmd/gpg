---
x-title: "Sigstore, Cosign i podwójne podpisywanie"
x-desc: "Jeden wyczerpujący artykuł o Sigstore — czym jest Sigstore, czym jest Cosign, jak współdziałają Fulcio i Rekor; scenariusze weryfikacji artefaktów podpisanych w Sigstore z perspektywy użytkownika końcowego; porównanie z GPG; kwestia zaufania przedinstytucjonalnego; strategia podwójnego podpisywania i kiedy się ona opłaca. **Niezależny od konkretnego projektu; rozpoznawczy.**"
x-sidebar: "Sigstore, Cosign i podwójne podpisywanie"
x-keywords: "sigstore, cosign, fulcio, rekor, transparency log, keyless signing, oci, container, slsa, supply chain, gpg vs sigstore, double-signing, dual signing, cncf, cosign verify, end user"
x-json-ld:
  '@context': https://schema.org
  '@graph':
    - '@type': TechArticle
      headline: "Sigstore, Cosign i podwójne podpisywanie"
      inLanguage: 'pl'
      about: "Ekosystem Sigstore / Cosign, porównanie z GPG i podwójne podpisywanie"
---

# Sigstore, Cosign i podwójne podpisywanie

W 2026 roku w bezpieczeństwie łańcucha dostaw oprogramowania dominują dwa odrębne paradygmaty podpisywania. **GPG** od lat 90. jest de facto standardem podpisywania oprogramowania; **Sigstore** to nowszy (2021+) ekosystem oparty na podpisywaniu *bezkluczowym* (keyless), za którym stoją dostawca tożsamości OIDC i publiczny log transparentności. To zbiorczy artykuł o Sigstore: przegląd ekosystemu (Cosign / Fulcio / Rekor), scenariusze weryfikacji po stronie użytkownika końcowego, porównanie z GPG, rozróżnienie dotyczące zaufania przedinstytucjonalnego oraz strategia podwójnego podpisywania.

> **Status: rozpoznanie tematu.** W chwili pisania tego tekstu zespół x-cmd nie przyjął żadnego z tych podejść do faktycznego podpisywania wydań.

## Scenariusze użytkownika końcowego: weryfikacja artefaktów podpisanych przez Sigstore

Jeśli jako użytkownik końcowy weryfikujesz artefakt podpisany przez Sigstore (obraz kontenera OCI, blob z dołączonym wynikiem `cosign sign-blob` itp.), typowy przebieg wygląda tak:

### Scenariusz A: weryfikacja obrazu kontenera

```sh
# Install cosign (https://docs.sigstore.dev/cosign/installation/)
# Then:
cosign verify --keyless \
  ghcr.io/example/app:v1.2.3 \
  --certificate-identity-regexp '^https://github.com/example/.*$' \
  --certificate-oidc-issuer 'https://token.actions.githubusercontent.com'
```

Polecenie sprawdza, czy:

1. Podpis powstał z użyciem certyfikatu wydanego przez Fulcio z oczekiwanym wystawcą OIDC (tutaj GitHub Actions).
2. Tożsamość w certyfikacie pasuje do oczekiwanego wzorca (tutaj wszystko pod `github.com/example/`).
3. Podpis jest zapisany w Rekor z poprawnym dowodem włączenia (inclusion proof).
4. Skrót obrazu zgadza się z podpisanym skrótem.

Oczekiwane wyjście kończy się na `Verified OK`. Cokolwiek innego (`FAILED to verify`, nieoczekiwana tożsamość OIDC) oznacza: zatrzymaj się i zbadaj sprawę.

### Scenariusz B: weryfikacja bloba z odłączonym podpisem, certyfikatem i bundle

W przypadku artefaktów, które nie są obrazami kontenerów (RPM, tarball z wydaniem, plik binarny), wydawca zwykle dostarcza podpis w postaci trzech osobnych plików obok artefaktu:

```text
package.rpm        ← the artifact
package.rpm.sig    ← the signature (binary or base64)
package.rpm.cert   ← the Fulcio certificate
package.rpm.bundle ← the Rekor inclusion proof
```

Weryfikacja:

```sh
cosign verify-blob \
  --signature package.rpm.sig \
  --certificate package.rpm.cert \
  --bundle package.rpm.bundle \
  --certificate-identity your-identity \
  --certificate-oidc-issuer https://your-idp/ \
  package.rpm
```

Oczekiwane wyjście kończy się na `Verified OK`.

### Scenariusz C: sprawdzenie tożsamości OIDC

Tożsamość OIDC to najważniejsza rzecz do zweryfikowania: w Sigstore jest kryptograficznym odpowiednikiem „podpisu” wydawcy. Typowa tożsamość podpisująca w CI:

```text
https://github.com/example/app/.github/workflows/release.yml@refs/tags/v1.2.3
```

Wydawca mówi ci, czego się spodziewać, a ty przypinasz to dosłownie w `cosign verify`. Jeśli pole tożsamości w certyfikacie się nie zgadza, podpis wytworzyło coś innego, być może atakujący, który akurat miał wtedy kontrolę nad kontem OIDC.

### Częste pułapki (użytkownik końcowy)

- **Błędne wyrażenie regularne dla tożsamości OIDC.** Zbyt luźny wzorzec (`.*example.*`) akceptuje więcej, niż było zamierzone. Przypnij konkretnie ten workflow / repozytorium, któremu ufasz.
- **Nieaktualne `--certificate-identity-regexp`.** Jeśli wydawca zmieni ścieżkę pliku workflow, wyrażenie przestanie pasować. Aktualizuj je przy każdym nowym wydaniu.
- **Brak bundle.** Bez `--bundle` cosign awaryjnie pobiera dane z publicznego Rekor, co użytkownikom końcowym wystarcza, ale jest wolniejsze. Wydawcy dostarczający artefakty do użytku offline powinni dołączać dowód włączenia w bundle.
- **Mylenie Cosign z Docker Content Trust.** To różne ekosystemy; `cosign verify` nie sprawdza podpisów `DOCKER_CONTENT_TRUST` i odwrotnie.

## Streszczenie w jednym akapicie

**Sigstore** to projekt (pierwotnie od Google, obecnie projekt CNCF o statusie graduated pod egidą Linux Foundation), który zapewnia *bezkluczowe* podpisywanie oprogramowania: krótkotrwałe certyfikaty powiązane z tożsamościami OIDC, zapisywane w publicznym logu typu append-only, wraz z narzędziami do weryfikacji. **Cosign** to narzędzie CLI projektu Sigstore do podpisywania i weryfikowania obrazów kontenerów, blobów, atestacji i podobnych artefaktów. **Fulcio** to urząd certyfikacji wydający krótkotrwałe certyfikaty do podpisywania. **Rekor** to log transparentności, który publicznie rejestruje każde zdarzenie podpisania. Razem pozwalają zespołowi publikować podpisane artefakty *bez zarządzania jakimkolwiek długoterminowym kluczem prywatnym*. Coś za coś: tożsamość podpisującą zakotwicza dostawca tożsamości OIDC (zwykle GitHub lub Google), a nie klucz będący w posiadaniu zespołu.

## Trzy elementy

![cosign](https://repo.x-cmd.io/cosign.svg)

### Cosign — CLI

Cosign to narzędzie, z którym pracuje użytkownik. Robi dwie rzeczy: **podpisuje** (tworzy podpis, certyfikat i wpis w logu transparentności) oraz **weryfikuje** (sprawdza, czy podpis pochodzi od konkretnej tożsamości i czy jest zapisany w Rekor).

Typowe polecenia:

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

`--keyless` to w 2026 roku ustawienie domyślne: cały sens Sigstore polega na tym, że nie potrzebujesz długoterminowego klucza prywatnego.

### Fulcio — urząd certyfikacji

Fulcio to CA wydający krótkotrwałe certyfikaty do podpisywania. Gdy uruchamiasz `cosign sign --keyless`:

1. Cosign prosi twojego dostawcę tożsamości OIDC (zwykle GitHub Actions lub `gh auth login`) o token tożsamości OIDC, czyli podpisany JWT stwierdzający „jestem użytkownikiem X w organizacji Y”.
2. Cosign wysyła ten token do Fulcio.
3. Fulcio weryfikuje token OIDC, a następnie wydaje certyfikat X.509 do podpisywania, który wiąże tożsamość OIDC (np. `https://github.com/example/.github/workflows/release.yml@refs/tags/v1.2.3`) ze świeżym kluczem publicznym wygenerowanym na potrzeby tego zdarzenia podpisania.
4. Certyfikat wygasa po ok. 10 minutach (Fulcio ma domyślnie skonfigurowane krótkie okresy ważności certyfikatów).
5. Cosign używa pasującego klucza prywatnego do podpisania artefaktu, po czym wyrzuca ten klucz.

Podpisany artefakt, podpis i certyfikat trafiają następnie do Rekor w celu zapisania w logu transparentności.

### Rekor — log transparentności

Rekor to działające w trybie append-only, połączone skrótami drzewo Merkle'a obejmujące wszystkie zdarzenia podpisania przetworzone przez sieć Sigstore. Przy każdym podpisaniu Cosign pakuje podpis, certyfikat i skrót artefaktu i przesyła je jako wpis do Rekor; Rekor zwraca dowód włączenia wiążący wpis z korzeniem drzewa Merkle'a.

Praktyczne konsekwencje:

- Każde zdarzenie podpisania jest **publiczne**, a wszelka manipulacja nim jest **wykrywalna**.
- Rekor rośnie bez końca; pełne węzły przechowują całe drzewo.
- Rekor jest prowadzony przez projekt Sigstore; klienci łączą się z publiczną instancją pod `rekor.sigstore.dev`, ale mogą też uruchomić własną.

### Narzędzia pomocnicze

Ekosystem uzupełnia kilka innych narzędzi:

- **gitsign** — podpisuje commity Git za pomocą Sigstore (Cosign + Fulcio + Rekor) zamiast GPG. Bezpośredni zamiennik `git commit -S`.
- **integracja z policy-controller / kyverno** — webhooki admission w Kubernetes, które odrzucają każdy obraz podpisany przez Cosign, którego podpis nie weryfikuje się względem skonfigurowanej tożsamości.
- **SLSA provenance** — narzędzia Sigstore często podpisują i weryfikują atestacje SLSA provenance (in-toto) obok podpisów artefaktów.
- **integracja z The Update Framework (TUF)** — metadane TUF można podpisywać za pomocą Cosign.

## Typowy przebieg podpisywania i weryfikacji

### Podpisywanie (strona wydawcy)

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

### Weryfikacja (strona odbiorcy)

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

Każdy krok można sprawdzić niezależnie.

## Sigstore a GPG

| Wymiar                    | GPG (tradycyjnie)                                              | Sigstore (keyless)                                                  |
| ---                       | ---                                                            | ---                                                                  |
| **Podstawowy mechanizm**  | Podpisujesz długoterminowym kluczem prywatnym; weryfikujesz pasującym kluczem publicznym. | Podpisujesz krótkotrwałym certyfikatem (ok. 10 min) powiązanym z tożsamością OIDC; weryfikujesz przez łańcuch certyfikatów i wpis w logu transparentności. |
| **Ciężar poświadczeń**    | Długoterminowy klucz prywatny, który trzeba wygenerować, dystrybuować, rotować i chronić. Wyciek = ryzyko fałszerstw z datą wsteczną przez cały okres życia klucza. | Brak długoterminowego klucza. Nowa para kluczy powstaje przy każdym podpisaniu wewnątrz procesu podpisującego; część prywatna jest niszczona natychmiast po użyciu. |
| **Korzeń zaufania**       | Klucz publiczny dostarczony zaufanym kanałem (HTTPS z domeny kontrolowanej przez zespół) oraz to, co odbiorca zaimportuje do swojego keyringa. | Dostawca tożsamości OIDC (GitHub, Google itd.), który poręcza za tożsamość podpisującą, oraz log transparentności Sigstore (Rekor), który publicznie rejestruje każde zdarzenie podpisania. |
| **Audyt / niezaprzeczalność** | Słabe: podpis mówi „ten klucz podpisał ten artefakt”, ale w żaden publiczny, weryfikowalny sposób nie mówi, gdzie ani kiedy. | Silne: każdy podpis jest odzwierciedlony w Rekor wraz z tożsamością OIDC, skrótem artefaktu i znacznikiem czasu. Każdy może sprawdzić, kto co podpisał, kiedy i z jakiej tożsamości. |
| **Dopasowanie do ekosystemu** | Natywne dla RPM / DEB / Apt / Pacman. Weryfikacja wbudowana w menedżery pakietów na poziomie systemu operacyjnego. | Natywne dla obrazów kontenerów OCI, kontrolerów admission w Kubernetes, pakietów npm, atestacji GitHub Actions. W 2026 roku ograniczone wsparcie w systemowych menedżerach pakietów. |
| **Unieważnianie**         | Możliwe za pomocą certyfikatu unieważniającego OpenPGP, ale rozesłanie samego unieważnienia to problem do rozwiązania ręcznie. | Niejawne: certyfikaty z założenia są krótkotrwałe; unieważnienie następuje automatycznie (brak nowego certyfikatu = brak nowego podpisu). |
| **Podłoże zaufania**     | Peer-to-peer: każdy może podpisywać, każdy może przypinać; działa dla osób prywatnych i projektów przedinstytucjonalnych. | Instytucjonalne: zakotwiczone w dostawcy tożsamości OIDC (GitHub, Google, …); wymaga bycia znanym podmiotem. |

### Analiza korzenia zaufania

**Łańcuch zaufania GPG** przebiega przez trzy warstwy:

1. Matematyka: poprawność podpisu (zawsze zachodzi, jeśli nikt nie manipulował parą kluczy).
2. Klucz: *konkretne bajty* klucza publicznego importowanego przez odbiorcę. Odcisk klucza (fingerprint) to 160-bitowe zobowiązanie; jeśli masz właściwe bajty, jesteś kryptograficznie związany z tym, kto je wytworzył.
3. Kanał: sposób, w jaki odbiorca zdobył te bajty. Tu spoczywa faktyczne zaufanie: `https://x-cmd.com/gpg/`, podpisane tarballe z wydaniami, curl zweryfikowany przez USB. Obrona: zaufany kanał
+ przypięcie odcisku klucza.

**Łańcuch zaufania Sigstore** przebiega przez:

1. Matematykę: poprawność podpisu względem krótkotrwałego certyfikatu.
2. Certyfikat: wydany przez Fulcio certyfikat x.509, który wiąże tożsamość OIDC z kluczem publicznym wygenerowanym dla tego jednego zdarzenia podpisania.
3. Wpis w logu: rekord Rekor, który utrwala certyfikat, skrót artefaktu i tożsamość OIDC w drzewie Merkle'a, którego korzeń jest okresowo publikowany.

### Zaufanie subiektywne: GPG jako mechanizm przedinstytucjonalny

Projekt GPG ma cechę, którą łatwo przeoczyć w porównaniach technicznych: to *przedinstytucjonalny* mechanizm zaufania. Dwie strony mogą ustanowić kryptograficzny, dopuszczalny w sądzie dowód tożsamości i porozumienia, zanim którakolwiek z nich stanie się osobą, podmiotem prawnym czy zarejestrowaną organizacją.

Działa to dlatego, że łańcuch zaufania GPG jest *peer-to-peer*: ufasz konkretnemu kluczowi, bo tak zdecydowałeś, a nie dlatego, że poręczyła za niego jakaś instytucja. Łańcuch kończy się na twoim własnym osądzie (zaufaniu subiektywnym), a gdy ten osąd zostanie zapisany (np. zaimportowałeś klucz do keyringa), dalej działa już matematyka.

Projekt Sigstore kończy się natomiast na *dostawcy tożsamości (IdP) OIDC*, zwykle GitHubie, Google lub Microsofcie. To podmioty instytucjonalne posiadające osobowość prawną. Tożsamość podpisująca w Sigstore to *ktoś, za kogo IdP zgodził się poręczyć*. W większości zastosowań komercyjnych jest to przydatne, ale ma warunek wstępny: IdP musi chcieć wydać ci token tożsamości, a do tego zwykle potrzebne jest konto, metoda płatności, organizacja lub inne instytucjonalne zakotwiczenie.

Konkretnie:

- **Anonimowi kontrybutorzy OSS** mogą podpisywać swój kod za pomocą GPG, a dalsi odbiorcy mogą przypiąć ich odcisk klucza, i nikt nie musi być przy tym osobą ani firmą.
- Ten sam kontrybutor prawdopodobnie nie może w ten sam sposób korzystać z Sigstore, bo nie ma organizacji na GitHubie ani równoważnego zakotwiczenia instytucjonalnego, z którym mógłby powiązać swoją tożsamość podpisującą.

To również istotna właściwość *prawna*. Odcisk klucza jest w wielu jurysdykcjach *dopuszczalnym dowodem* na to, że dany dokument lub artefakt podpisał posiadacz pasującego klucza prywatnego. Łańcuch zaufania jest bezpośredni, bez pośredników, co niektóre porządki prawne uznają za mocniejszy dowód autorstwa niż atestację instytucjonalną, która zależy od tego, czy strona trzecia pozostanie wiarygodna i rozliczalna. (Zależy od jurysdykcji; to nie jest porada prawna.)

Nie oznacza to ogólnie, że „GPG > Sigstore”: instytucjonalne zakotwiczenie Sigstore jest w kontekstach komercyjnych zaletą. To powód, by przed wyborem zastanowić się, *jakiego rodzaju zaufania faktycznie potrzebujesz*, i uznać, że oba paradygmaty są zoptymalizowane pod różne scenariusze.

## Granice zastosowań

**GPG to właściwy wybór, gdy:**

- Artefakt jest konsumowany przez systemowy menedżer pakietów (`dnf`, `yum`, `apt`, `zypper`, `pacman`). Mają one natywnie wbudowaną weryfikację OpenPGP i domyślnie odmówią instalacji niepodpisanych pakietów RPM / DEB.
- Ekosystem jest konserwatywny: RHEL, CentOS, Rocky, Debian, Ubuntu LTS, SUSE, Alpine, dystrybucje Linuksa dla systemów wbudowanych.
- Odbiorcami są administratorzy utrzymujący starszą infrastrukturę, w której narzędzia do weryfikacji Sigstore nie są dostępne.
- Podpisujący nie ma (lub nie chce mieć) tożsamości firmowej / organizacyjnej.

**Sigstore to właściwy wybór, gdy:**

- Artefaktem jest obraz kontenera, zasób Kubernetes lub atestacja łańcucha dostaw oprogramowania (SLSA / in-toto).
- Odbiorca ma kontrolery admission w Kubernetes albo systemy CI/CD, które już integrują weryfikację Sigstore (`cosign verify`, `kyverno`, policy controllery itp.).
- Zespół chce weryfikowalnych, publicznych śladów audytowych, kto co i kiedy podpisał, bez zobowiązywania się do dyscypliny długoterminowego zarządzania kluczami.
- Zespół ma tożsamość instytucjonalną (organizację na GitHubie lub coś podobnego), w której można zakotwiczyć tożsamość podpisującą.

**Żadne z nich w pojedynkę nie jest właściwym wyborem, gdy:** artefakt musi nadawać się do użycia zarówno w starych (poziom systemu operacyjnego), jak i nowych (cloud-native) ekosystemach. Zobacz „podwójne podpisywanie” poniżej.

## Strategia podwójnego podpisywania

**Podwójne podpisywanie** (ang. double-signing, czasem dual-signing) polega na utworzeniu dwóch niezależnych podpisów tego samego artefaktu, po jednym w każdym paradygmacie. Odbiorca weryfikuje podpis pasujący do jego narzędzi; odbiorcy z drugiego ekosystemu weryfikują swój; nikt nie musi zmieniać narzędzi, żeby przyjąć artefakt.

Typowy pipeline dla pakietu RPM:

1. Zbuduj `.rpm` (niepodpisany).
2. **Warstwa GPG.** `rpmsign --addsign package.rpm` — osadza nagłówek z podpisem OpenPGP w metadanych RPM.
3. **Warstwa Sigstore.** `cosign sign-blob package.rpm` — tworzy odłączony podpis (`sig`) i certyfikat (`cert`) odwołujące się do wpisu w logu Rekor.
5. Opublikuj artefakt, `sig` + `cert` + bundle z cosign oraz publiczny klucz GPG.

### Kiedy podwójne podpisywanie się opłaca

Podwójne podpisywanie jest warte dodatkowego kosztu CI i przechowywania, gdy:

- Z artefaktu korzystają **oba** ekosystemy (systemowe menedżery pakietów *oraz* narzędzia cloud-native do łańcucha dostaw).
- Zespół udźwignie narzut operacyjny: dwukrotne podpisywanie w CI, publikowanie dwóch zestawów artefaktów, dokumentowanie dwóch ścieżek weryfikacji.
- Model zagrożeń zespołu obejmuje zarówno stare, jak i nowe powierzchnie ataku.

Konkretne zespoły / projekty, w których to się sprawdziło: Kubernetes upstream (podpisuje obrazy kontenerów za pomocą cosign, a tarballe ze źródłami za pomocą GPG); kilka dystrybucji Linuksa dostarczających artefakty cloud-native obok pakietów systemowych; sam projekt Sigstore.

### Kiedy podwójne podpisywanie to przesada

Podwójne podpisywanie **nie** jest warte zachodu, gdy:

- Odbiorcy należą wyłącznie do jednego ekosystemu.
- Artefakt nie jest ponownie wykorzystywany w innych kontekstach.
- Zespołu nie stać na podwojoną złożoność CI.

### Uwagi o pipelinie hybrydowym

Jeśli przyjmiesz podwójne podpisywanie, warto pamiętać o kilku praktycznych kwestiach:

- **Kolejność ma znaczenie.** Najpierw podpisz za pomocą GPG (modyfikuje to nagłówek RPM), potem podpisz wynikowy RPM za pomocą cosign. Przy odwrotnej kolejności cosign podpisywałby stan sprzed GPG, a podpis GPG nie byłby objęty przez Rekor.
- **Zakres logu transparentności.** Rekor zapisuje skrót artefaktu z chwili podpisania. Podpis cosign obejmuje RPM po podpisaniu przez GPG.
- **Koszt rotacji kluczy.** Warstwa GPG nadal wymaga planu rotacji kluczy; warstwa Sigstore rotuje się sama (certyfikaty są krótkotrwałe). Obie warstwy mają niezależne rytmy operacyjne.
- **Dokumentacja.** Zespół musi utrzymywać dokumentację dwóch ścieżek weryfikacji. README / docs muszą zawierać przepisy zarówno dla `rpm -K`, jak i `cosign verify-blob`.

## Adopcja Sigstore (2026)

Sigstore uzyskał w CNCF status graduated w 2023 roku i jest dziś używany produkcyjnie przez:

- **Kubernetes** upstream — podpisane artefakty wydań i obrazy kontenerów.
- **GitHub** — CLI `gh` może podpisywać wydania za pomocą Cosign.
- **npm** — atestacje pakietów npm oparte na sigstore.
- **Kilka dystrybucji Linuksa** — obok podpisywania pakietów systemowych za pomocą GPG.
- **Sam projekt Sigstore** — podpisuje własne pliki binarne zarówno GPG, jak i Cosign.

## Ograniczenia Sigstore

Kilka rzeczy, o których warto pamiętać:

- **Niezawodność IdP OIDC.** Łańcuch zaufania Sigstore kończy się na dostawcy tożsamości OIDC. Jeśli twoja organizacja na GitHubie zostanie przejęta, atakujący może wystawiać certyfikaty do podpisywania jako ty. Obroną jest utwardzenie tożsamości OIDC (bezpieczeństwo organizacji, ochrona gałęzi, obowiązkowe 2FA itd.).
- **Rozrost Rekor.** Drzewo Merkle'a w Rekor działa w trybie append-only i rośnie bez końca. Pełne węzły Rekor przechowują całe drzewo; lekkie klienty mogą weryfikować dowody włączenia względem opublikowanego punktu kontrolnego.
- **Okna weryfikacji ograniczone czasem.** Certyfikaty Fulcio wygasają po ok. 10 minutach. Podpisy w chwili podpisania poświadczają się same, ale ustalenie ich dalszej ważności wymaga sprawdzenia logu transparentności.
- **Brak wsparcia w systemowych menedżerach pakietów (na razie).** W 2026 roku `dnf`, `apt` itd. nie weryfikują natywnie podpisów Cosign. W dystrybucji na poziomie systemu operacyjnego nadal stosuje się GPG.
- **Brak tożsamości przedinstytucjonalnej.** Sigstore potrzebuje zakotwiczenia instytucjonalnego. Anonimowy kontrybutor OSS, który go nie ma, nie może podpisywać za pomocą Sigstore tak, jak podpisywałby za pomocą GPG.

## Co czytać dalej

- [0. Przegląd x-cmd/gpg](./0-x-cmd-gpg-overview.en.md) — czym jest to repozytorium i jaka jest polityka jego utrzymania.
- [1. Czym jest GPG i jak go używać?](./1-what-is-gpg-and-how-do-i-use-it.en.md) — wprowadzenie dla użytkownika końcowego; odcisk klucza jako kotwica zaufania.
- [3. Strategia kluczy rocznych](./3-annual-key-strategy-explained.en.md) — kompromisy przy długoterminowej rotacji kluczy GPG; łączy się z warstwą Sigstore, jeśli przyjmiesz podwójne podpisywanie.
- [4. Konwencje nazewnictwa UID w GPG](./4-gpg-uid-naming-conventions.en.md) — ™/® w UID; ochrona marki to robota na inne miejsce.
- [`CONTRIBUTING.md`](../CONTRIBUTING.md) — konwencje pipeline'u po stronie wydań, gdy strategia podpisywania zostanie już wybrana.

## Źródła

- [Strona główna projektu Sigstore](https://www.sigstore.dev/)
- [Dokumentacja Cosign](https://docs.sigstore.dev/policy-controller/overview)
- [Fulcio — CA projektu Sigstore](https://github.com/sigstore/Fulcio)
- [Rekor — log transparentności Sigstore](https://github.com/sigstore/Rekor)
- [RFC 4880 — OpenPGP Message Format](https://datatracker.ietf.org/doc/html/rfc4880)
