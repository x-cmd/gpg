---
x-title: "Strategia kluczy rocznych — eksploracja projektowa"
x-desc: "Projekt rozważany przez zespół x-cmd: podział na dwa klucze (społecznościowy + roczny), powody, dla których kryptograficznie jest „bez daty wygaśnięcia”, a operacyjnie z „coroczną rotacją”, oraz cykl przepakowywania i ponownego podpisywania dla użytkowników, którzy potrzebują starszego artefaktu podpisanego na nowo kluczem z bieżącego roku. **Wyłącznie rozważania — jeszcze niewdrożone.**"
x-sidebar: "Strategia kluczy rocznych — eksploracja projektowa"
x-keywords: "klucz roczny, enterprise, łańcuch dostaw, bez daty wygaśnięcia, rotacja, przepakowanie, ponowne podpisanie, lts, izolacja roczna, key-2026, eksploracja projektowa"
x-json-ld:
  '@context': https://schema.org
  '@graph':
    - '@type': TechArticle
      headline: "Strategia kluczy rocznych — eksploracja projektowa"
      inLanguage: 'pl'
      about: "Rozważana strategia kluczy x-cmd dla łańcucha dostaw"
---

# Strategia kluczy rocznych — analiza projektowa

> **Status: rozważania.** W chwili pisania zespół x-cmd nie przyjął jeszcze pipeline wydań z wieloma kluczami. Ten artykuł omawia projekt *kandydujący* — jak wyglądałby podział na dwa klucze, dlaczego kryptograficznie „bez wygaśnięcia”, a operacyjnie „roczna rotacja” to kształt, który da się obronić, i jak działałby cykl przepakowywania i ponownego podpisywania — i należy go traktować jako analizę, a nie opis tego, co działa dziś na produkcji. Resztę artykułu czytaj jako „gdybyśmy przyjęli ten projekt, tak by się zachowywał i takie kompromisy by tworzył”.

Projekt kandydujący ma dwa elementy, które na pierwszy rzut oka wyglądają nietypowo: dwa publikowane klucze zamiast jednego, przy czym jeden z nich jest rotowany co roku kalendarzowego, ale kryptograficznie ustawiony tak, by nigdy nie wygasał. Ten artykuł to szczegółowa analiza. Wyjaśnia, skąd taki kształt projektu, przed czym chroni każda decyzja i gdzie pozostawiono zamierzone luki.

## Model dwóch kluczy (kandydat)

W tym projekcie każde wydanie dostarczałoby dwa podpisane artefakty:

| Artefakt                          | Podpisany przez   | Przeznaczenie                                                        |
| ---                               | ---               | ---                                                                  |
| `x-cmd.rpm` / `x-cmd.deb`         | klucz `official`  | Edycja społecznościowa. Jeden import, każda kolejna aktualizacja weryfikuje się po cichu. |
| `x-cmd-annual-<year>.rpm` / `.deb`| klucz `key-<year>` | Edycja zgodności. Roczna izolacja na potrzeby audytów finansowych i urzędowych. |

Oba klucze znajdowałyby się w tym repozytorium w `keyring/`, oba byłyby udokumentowane w `index.tsv` i oba zebrane w `keyring/keyring.asc`. Projekt zakłada publikowanie obu, ponieważ obie grupy odbiorców mają różne modele zagrożeń i ograniczenia operacyjne — połączenie ich w jeden klucz zmusiłoby jedną z grup do przyjęcia kompromisów drugiej.

Edycja społecznościowa byłaby zoptymalizowana pod **bezproblemowe aktualizacje**. Użytkownik instaluje pakiet raz, główny klucz zostaje zaimportowany, a każdy kolejny pakiet — w tym poprawki bezpieczeństwa, wydania punktowe i podbicia wersji — weryfikuje się po cichu bez żadnej ingerencji. Nie byłoby corocznego obowiązku „odnów klucz” ani związanego z kalendarzem momentu, w którym host bez nadzoru nagle zaczyna nie przechodzić weryfikacji podpisów.

Edycja roczna byłaby zoptymalizowana pod **ścisłą audytowalność rok do roku**. Zespół finansowy lub urzędowy musi móc powiedzieć: „wszystko, co wdrożyliśmy w 2026 roku, było podpisane kluczem izolacyjnym 2026, a ten klucz nigdy nie podpisał niczego z 2025 ani 2027”. Kosztem jest coroczna rotacja klucza; zyskiem — czysty ślad audytowy dla każdego roku.

## Kryptograficznie „bez wygaśnięcia”, operacyjnie „roczny”

Najbardziej nieintuicyjny element projektu to wygaśnięcie klucza rocznego: **nie miałby żadnego**. Kryptograficznie klucz prywatny byłby ustawiony tak, by nigdy nie wygasał. Operacyjnie byłby traktowany tak, jakby wygasał — klucz prywatny `key-2026` podpisuje tylko artefakty z 2026 roku, a na przełomie roku część prywatna zostaje „zapieczętowana” (nie da się nią składać nowych podpisów) i przejmuje `key-2027`.

Wynika to z dwóch przeciwstawnych sił:

### Higiena kryptograficzna wymaga twardego wygaśnięcia

Standardową praktyką GPG jest ustawienie daty wygaśnięcia klucza, aby w najgorszym razie, przy jego kompromitacji, szkody były ograniczone w czasie. Po wygaśnięciu nawet atakujący posiadający klucz prywatny nie sfałszuje podpisów, które klienci zaakceptują (zakładając, że klient sprawdza wygaśnięcie).

### Operacje nie znoszą twardego wygaśnięcia na produkcji

W środowisku enterprise twarde wygaśnięcie tworzy sztywną granicę SLA. W chwili wygaśnięcia klucza każdy host z artefaktem podpisanym tym kluczem zaczyna nie przechodzić `gpg --verify` przy rutynowych skanach bezpieczeństwa — także hosty w trakcie aktualizacji, rollbacku czy po prostu pozostawione bez nadzoru. Alert „key expired” o 2 w nocy w niedzielę na produkcji bez dyżurującej obsługi to incydent z wybudzaniem, który tylko czeka, by się zdarzyć, i spór o service credit, który tylko czeka na zgłoszenie.

### Rozważany kompromis

Projekt łączy to, co najlepsze z obu światów: **brak kryptograficznego wygaśnięcia, ścisła izolacja operacyjna**. Klucz prywatny `key-2026` nigdy nie wygasałby formalnie; klienci z zainstalowanymi artefaktami z przełomu 2026 → 2027 nadal weryfikowaliby oba. Część prywatna jest jednak fizycznie pieczętowana na koniec roku, więc nie podpisze niczego nowego, a artefakty z 2027 przejmuje świeży `key-2027`. Każdy roczny ślad audytowy pozostaje czysty, bo żaden artefakt nie jest podpisany oboma kluczami.

Odbiorcy weryfikowaliby artefakty sprzed i po rotacji, nigdy nie trafiając na błąd „key expired”, a każdy roczny log audytowy jednoznacznie wskazywałby, który klucz co podpisał.

## Dlaczego nie 398 / 397 / 380 dni

Te liczby — zwłaszcza 398 — są związane z ekosystemem Web PKI (certyfikaty SSL/TLS). CA/Browser Forum w ciągu 2026 roku skróciło okres ważności publicznych certyfikatów TLS do mniej niż 200 dni. Podpisywanie kodu to osobny ekosystem i ten harmonogram go nie obowiązuje, ale użycie starej liczby 398 dni w kontekście podpisywania kodu wygląda jak kopiuj-wklej z niewłaściwego standardu. Bystry recenzent bezpieczeństwa uznałby to w przeglądzie całej postawy za „zespół nie rozumie, które standardy czego dotyczą”.

Czysta granica roku kalendarzowego (`365 days` w kategoriach biznesowych, „bez wygaśnięcia” kryptograficznie) wygląda na świadomą i celową. Pokrywa się też z tym, jak zespoły finansowe i zamówień publicznych już układają roczne cykle audytowe — rotacja techniczna zbiega się z rokiem obrachunkowym, więc łatwo ją wyjaśnić osobom nietechnicznym.

## Stare klucze pozostają dostępne po rotacji

Jeśli automatyzacja odbiorcy usuwa stary klucz roczny na przełomie roku, każdy host z zainstalowanym starszym artefaktem zacznie nie przechodzić własnych codziennych skanów podpisów („signed-by-key unknown”), a rutynowy skan bezpieczeństwa stanie się awarią produkcyjną.

Neutralne stanowisko projektu: repozytorium publikuje zarówno bieżący klucz (w `keyring/`), jak i każdy historyczny klucz roczny (w `keyring/archive/`). Odbiorcy mogą weryfikować artefakty sprzed i po rotacji, nigdy nie trafiając na błąd „key missing”. To autonomia, którą zostawiamy użytkownikowi — rola zespołu kończy się na „udostępnić bajty”; o lokalnej polityce decyduje operator.

Jeśli określony reżim zgodności wymaga z czasem usuwania historycznych kluczy, decyzja należy do operatora na jego własnych hostach — zespół nie zajmuje w tej sprawie stanowiska. Skutki „niezgodności z Twoimi wymogami compliance” obciążają operatora, który dokonał wyboru.

## Cykl przepakowywania i ponownego podpisywania (rozważany)

Klient enterprise w 2027 roku chce zainstalować artefakt z okolic 2025. Oryginalny podpis złożono kluczem `key-2025`, który klient mógł zaimportować albo nie. Nawet jeśli go ma, może chcieć artefakt ponownie podpisany kluczem `key-2027`, żeby jego log audytowy z 2027 był czysty.

Projekt obsługuje to przez **cykl przepakowywania i ponownego podpisywania**: starszy artefakt można ponownie podpisać kluczem z bieżącego roku bez rekompilacji ani modyfikacji upstreamowej binarki. Workflow CI uruchomiłby `rpmsign --addsign` na istniejącym pliku wydania, aby dodać nowy nagłówek podpisu; bajty wewnątrz pakietu pozostają niezmienione. Ponownie podpisany pakiet zostałby opublikowany jako nowy artefakt, a obie wersje (oryginalna podpisana przez key-2025 i ponownie podpisana przez key-2027) pozostają w historii wydań.

### Ponowne podpisywanie na żądanie

Ponownie podpisane starsze buildy byłyby publicznie hostowane obok wersji z oryginalnym podpisem, więc odbiorcy mogą wybrać tę, która pasuje do zaimportowanych przez nich kluczy.

Zespół nie podpisywałby proaktywnie na nowo każdego historycznego artefaktu w każdym cyklu wydań. Każdy może zweryfikować dowolny historyczny artefakt odpowiednim historycznym kluczem z `keyring/archive/` — to domyślne zachowanie GPG, które nie wymaga od zespołu żadnych działań. Klienci, którzy chcą, by zespół wziął na siebie ponowne podpisywanie, mogą poprosić o konkretne artefakty przez kanały wsparcia zespołu; to, czy i jak szybko dany artefakt zostanie podpisany, zależy od relacji serwisowej z klientem.

## Jak to *mogłoby* wyglądać w `index.tsv` (przykład)

Projekt dwóch kluczy w całości mieściłby się w manifeście repozytorium. **Poniższa tabela jest wyłącznie przykładowa — w `index.tsv` nie ma dziś takich wierszy.** Pokazuje, jak wyglądałby schemat, gdyby zespół przyjął ten projekt:

```tsv
handle          uid              fingerprint    created     purpose
official        <uid>            <fingerprint>  <date>      release-signing,package-signing
key-2026        <uid>            <fingerprint>  <date>      package-signing-yearly
key-2027        <uid>            <fingerprint>  <date>      package-signing-yearly
```

W tym projekcie `key-2025` i wcześniejsze roczniki po rotacji trafiałyby do `keyring/archive/`.

Odbiorca, który chce zweryfikować `x-cmd-annual-2026.rpm`:

```sh
# Pull the 2026 annual key directly
curl -fsSL https://raw.githubusercontent.com/x-cmd/gpg/main/keyring/key-2026.asc \
  | gpg --import

# Confirm the fingerprint matches index.tsv
awk -F'\t' '$1=="key-2026" { print $3 }' index.tsv

# Verify the package
rpm -K x-cmd-annual-2026.rpm
```

Odbiorca, który chce zweryfikować zarówno `x-cmd.rpm` (społecznościowy), jak i `x-cmd-annual-2026.rpm` (zgodność):

```sh
# Pull both keys via the aggregate
curl -fsSL https://raw.githubusercontent.com/x-cmd/gpg/main/keyring/keyring.asc \
  | gpg --import

# Verify both packages
rpm -K x-cmd.rpm
rpm -K x-cmd-annual-2026.rpm
```

## Co czytać dalej

- [5. Weryfikacja klucza](./1-what-is-gpg-and-how-do-i-use-it.en.md) — przepis w trzech krokach: pobierz → zaimportuj → porównaj, z omówieniem pułapek łudząco podobnego klucza i cache CDN.
- [6. Trzy sposoby pobierania pęku kluczy](./1-what-is-gpg-and-how-do-i-use-it.en.md) — surowy curl, `x gpg` oraz przekierowanie GitHub-Pages-via-x-cmd.com.
- [7. Podpisywanie RPM za pomocą GPG](./2-publishing-your-own-gpg-keyring.md) — praktyczny poradnik `rpmsign`, który powyższy cykl przepakowywania i ponownego podpisywania wywoływałby w czasie wydania.
