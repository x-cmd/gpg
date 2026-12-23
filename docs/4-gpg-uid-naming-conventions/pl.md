---
x-title: "Konwencje nazewnicze UID w GPG"
x-desc: "Analiza decyzji projektowej: czy umieszczać symbole znaków towarowych (™/®) w identyfikatorach użytkownika (User ID) kluczy GPG — cztery wymiary (bezpieczeństwo kryptograficzne, ochrona prawna, kodowanie w terminalu, kultura społeczności open source), tabela porównawcza czterech konwencji i zalecane ustawienie domyślne."
x-sidebar: "Konwencje nazewnicze UID w GPG"
x-keywords: "gpg, uid, identyfikator użytkownika, znak towarowy, tm, ®, podpisywanie pakietów, kultura open source, kodowanie w terminalu, antyphishing, ochrona marki, nazewnictwo"
x-json-ld:
  '@context': https://schema.org
  '@graph':
    - '@type': TechArticle
      headline: "Konwencje nazewnicze UID w GPG"
      inLanguage: 'pl'
      about: "Czy umieszczać symbole znaków towarowych w identyfikatorach użytkownika kluczy GPG"
---

# Konwencje nazewnictwa UID w GPG

Przed publikacją klucza GPG do podpisywania pakietów zespoły muszą w końcu rozstrzygnąć pewną kwestię projektową: czy umieszczać symbol znaku towarowego (`™` lub `®`) w identyfikatorze użytkownika klucza (User ID, UID). UID to czytelna dla człowieka etykieta, która pojawia się, gdy użytkownik uruchamia `gpg --list-keys` albo korzysta z dowolnego interfejsu pokazującego metadane klucza. *Nie* jest częścią materiału kryptograficznego (fingerprint i bity klucza pozostają takie same), ale wpływa na rozpoznawalność marki, wyświetlanie w terminalu i (w sytuacjach konfliktowych) na jasność prawną w razie podszywania się.

Poniżej omawiamy cztery aspekty, które zespoły zwykle biorą pod uwagę przy wyborze konwencji UID: bezpieczeństwo kryptograficzne, ochronę prawną, zgodność z kodowaniem w terminalach i odbiór w kulturze społeczności open source. Na końcu znajdziesz tabelę porównawczą i zalecane ustawienie domyślne.

## Czym właściwie jest UID?

UID klucza GPG to etykieta w formacie `Name (comment) <email>` zapisana w pakiecie user-id klucza. Właściciel klucza może ją edytować i nie bierze ona udziału w żadnej operacji kryptograficznej: weryfikacja opiera się na fingerprincie, a nie na tekście UID. UID to metadane służące do wyświetlania.

Typowe konwencje UID wyglądają tak:

```
Acme Corporation (Official Package Signing Key) <packages@acme.example>
```

Pierwsza część (`Acme Corporation`) to oznaczenie marki. Fragment w nawiasie (`Official Package Signing Key`) to etykieta przeznaczenia. Część w nawiasach ostrokątnych (`<packages@acme.example>`) to kontaktowy adres e-mail, choć w kluczach do podpisywania pakietów jest to często konto funkcyjne, a nie osobiste.

## Aspekt 1: bezpieczeństwo kryptograficzne

**Dodanie symbolu nie zmienia niczego w kwestii bezpieczeństwa.**

`dnf` / `rpm` / `gpg --verify` sprawdzają podpisy na podstawie matematycznej zależności między kluczem publicznym a prywatnym, a nie na podstawie ciągu UID. Niezależnie od tego, czy UID brzmi `Acme`, `Acme®`, `Acme™` czy `Acme (TM)`, podpisywane i weryfikowane bajty są te same. Symbol należy do metadanych; nie ma wpływu na ważność podpisu, fingerprint klucza ani budowanie zaufania.

Faktyczną obronę przed złośliwą podmianą zapewnia połączenie następujących środków:

- klucz prywatny trzymany z dala od publicznie dostępnej infrastruktury
- klucz publiczny udostępniany przez HTTPS z domeny kontrolowanej przez zespół
- fingerprint przypięty przez użytkowników na podstawie niezależnego źródła

Tekst UID nie ma dla żadnego z nich znaczenia.

## Aspekt 2: ochrona prawna i przeciwdziałanie phishingowi

Prawny argument za dodaniem `™`/`®` brzmi mniej więcej tak: jeśli zespół pozwie oszusta o naruszenie znaku towarowego, obecność oznaczenia na *własnych* kluczach zespołu utrudni oszustowi twierdzenie, że „nie wiedzieliśmy, że to marka” albo „po prostu użyliśmy zwykłego słowa”. W niektórych jurysdykcjach argument ten ma swoją wagę, w innych niewielką.

**Za (z symbolem):**

- Oszust kopiujący *samo* `Acme` może wiarygodnie twierdzić, że „to ogólny termin techniczny, a nie marka”. Dodanie `™` lub `®` czyni roszczenie do marki oczywistym i zostawia oszustowi mniej pola do dyskusji.
- Jeśli oszust skopiuje także formę *z symbolem* (`Acme™`), jest to wyraźny dowód celowego podszywania się, a jawne oznaczenie może pomóc sądowi stwierdzić umyślne naruszenie, co może zwiększyć odszkodowanie.

**Przeciw (bez symbolu):**

- Ochrona znaku towarowego opiera się zwykle na świadectwie rejestracji, a nie na tym, czy oznaczenie występuje w metadanych GPG. Większość jurysdykcji nie wymaga, by znak `™`/`®` widniał w każdym publicznym artefakcie, aby można było dochodzić praw do znaku.
- Argument prawny zakłada toczący się proces; w 99% przypadków, w których nikt nikogo nie pozywa, symbol nie daje w praktyce żadnej ochrony.

**Werdykt:** w sporach prawnych symbol pomaga *marginalnie*; ochrona i tak opiera się na rejestracji znaku towarowego i oficjalnym kanale dystrybucji. Nie traktuj tekstu UID jako głównej obrony przed phishingiem.

## Aspekt 3: kodowanie i wyświetlanie w terminalu

**`®` jest ryzykowne; `™` zwykle się sprawdza; zwykły tekst działa wszędzie.**

`®` (U+00AE) i `™` (U+2122) to prawidłowe znaki Unicode, ale w okrojonych terminalach i tych bez UTF-8 zachowują się różnie:

- Przy nowoczesnych ustawieniach regionalnych UTF-8 (`LANG=en_US.UTF-8` lub podobnych) oba wyświetlają się poprawnie w każdym przyzwoitym terminalu.
- W okrojonych lub przestarzałych środowiskach (starsze konfiguracje PuTTY / SecureCRT, niektóre dystrybucje wbudowane, obrazy bazowe alpine, logi CI usuwające UTF-8) `®` ma znacznie większą szansę niż `™`, że zamieni się w znak zastępczy (`Acme?`, `Acme\xAE` itp.). Dzieje się tak, ponieważ `®` leży w bloku Latin-1 Supplement (0x00A0–0x00FF), a niektóre starsze strony kodowe traktują bajty 0xA0–0xFF jako znaki sterujące; `™` leży w bloku dostępnym tylko w Unicode i zwykle wyświetla się spójnie, o ile ustawienia regionalne obsługują Unicode.
- `(TM)` (dosłownie siedem znaków ASCII) wygląda identycznie wszędzie, bo to zwykły tekst.

Zniekształcone wyświetlanie nie psuje weryfikacji (`gpg --verify` działa na bajtach, nie na glifach), ale wyraźnie szkodzi *profesjonalnemu wyglądowi* UID, gdy użytkownik wyświetla klucz w źle skonfigurowanym terminalu, czyli dokładnie wtedy, gdy wyrabia sobie zdanie o marce.

**Werdykt:** jeśli w ogóle używać jakiegoś symbolu, najbezpieczniejsze jest `(TM)` (czyste ASCII). `®`, a nawet `™` są technicznie w porządku na nowoczesnych systemach, ale niosą realne ryzyko, że w długim ogonie starych i okrojonych środowisk będą wyglądać na zepsute.

## Aspekt 4: kultura społeczności open source

Ten aspekt jest jak najbardziej realny, choć mniej uchwytny niż pozostałe.

UID kluczy GPG w infrastrukturze open source odczytuje się zwykle jako *etykiety tożsamości*, a nie *powierzchnię reklamową*. Historyczna praktyka widoczna u Red Hat, SUSE, Canonical, Debiana i podobnych to czyste, opisowe UID bez ozdobników w postaci `™`/`®`. Na przykład:

- Red Hat: `Red Hat, Inc. (release key 2) <security@redhat.com>`
- SUSE: `SUSE Linux Enterprise Server 12 ...`
- Canonical (Ubuntu): `Ubuntu Archive Automatic Signing Key <ftpmaster@ubuntu.com>`

Organizacje te mają ważne rejestracje znaków towarowych, ale ich UID w GPG są czysto opisowe. O ochronę marki dbają w nocie o znakach towarowych na dole strony internetowej i poprzez oficjalną domenę, a nie w metadanych GPG.

W praktyce ma to znaczenie, ponieważ gdy użytkownik uruchamia `sudo rpm --import` i w terminalu wyskakuje klucz z rzucającym się w oczy `®` lub `™`, wrażenie *jest* inne niż przy czystej etykiecie. Część użytkowników, zwłaszcza długi ogon administratorów pracujących w środowiskach o niskim zaufaniu i nauczonych podejrzliwości wobec wszystkiego, co wygląda na nachalne podkreślanie własnej marki, uznaje formę obwieszoną symbolami za zniechęcającą. Nie jest to duży efekt, ale istnieje.

## Porównanie czterech konwencji

| Konwencja                               | Przykład UID                                               | Zgodność | Prawo | Społeczność | Werdykt |
| ---                                     | ---                                                        | ---    | ---   | ---       | ---   |
| **1. Z symbolem (`®`)**                 | `Acme® (Official Package Signing Key) <…>`                 | ⚠️    | ✓✓    | –         | Unikaj: ryzyko związane z kodowaniem przeważa nad korzyścią prawną |
| **2. Z symbolem (`™`)**                 | `Acme™ (Official Package Signing Key) <…>`                 | ⚠️    | ✓✓    | –         | Dopuszczalna, ale zbędna |
| **3. Tekstowe `(TM)`**                  | `Acme (TM) (Official Package Signing Key) <…>`             | ✓✓    | ✓     | ≈         | Dopuszczalna, jeśli korzyść prawna to twardy wymóg |
| **4. Zwykły tekst (zalecane domyślnie)** | `Acme (Official Package Signing Key) <packages@acme.example>` | ✓✓    | ≈     | ✓✓        | Zalecana |

Objaśnienia do kolumn:

- **Zgodność** = niezawodność wyświetlania w okrojonych terminalach i tych bez UTF-8. `✓✓` = działa wszędzie; `⚠️` = realne ryzyko w długim ogonie starych i okrojonych środowisk.
- **Prawo** = marginalna wartość dowodowa przeciw phishingowi w ewentualnym procesie. `≈` nie oznacza zera (ochrona znaku towarowego opiera się na rejestracji i oficjalnym kanale); oznacza, że sam tekst UID nie odgrywa istotnej roli prawnej.
- **Społeczność** = subiektywne pierwsze wrażenie w społeczności open source.

## Zalecane ustawienie domyślne

Przyjmij konwencję 4, czyli czysty, opisowy UID bez symbolu:

```
Acme (Official Package Signing Key) <packages@acme.example>
```

Ochronę marki przenieś tam, gdzie jej miejsce:

- **`TRADEMARK.md`** w repozytorium projektu (i na stronie zespołu): jednoznaczna nota „Acme is a trademark of …” z odwołaniem do świadectwa rejestracji. To standardowe miejsce, w którym społeczność open source spodziewa się informacji o znakach towarowych.
- **Stopka strony zespołu**: ta sama nota, widoczna na każdej stronie, na której jest mowa o kluczu.
- **Przypinanie fingerprintu**: naucz użytkowników weryfikować fingerprint na podstawie niezależnego źródła, a nie rozpoznawać klucz po UID. UID to etykieta; kotwicą zaufania jest fingerprint.

Taki zestaw odpowiada temu, co robią Red Hat, SUSE, Canonical i Debian, i kieruje wysiłek na rzecz ochrony marki tam, gdzie przynosi on rzeczywisty skutek prawny i operacyjny.

## Kiedy odejść od zalecenia

Zespoły mające *konkretny*, wrogi problem ze znakiem towarowym (znany z nazwy konkurent publikujący łudząco podobne klucze, trwające kampanie phishingowe wymierzone w markę zespołu) mogą rozsądnie wybrać konwencję 3 (tekstowe `(TM)`). Ryzyko związane z kodowaniem jest zerowe, a niewielki zysk w jasności prawnej jest realny. Konwencje 1 i 2 trudno polecić: ryzyko związane z kodowaniem jest realne, a korzyść prawna zbyt mała, by je zrównoważyć.

## Co czytać dalej

- [1. Czym jest GPG i jak go używać?](./1-what-is-gpg-and-how-do-i-use-it.en.md): perspektywa użytkownika końcowego; fingerprint jako kotwica zaufania.
- [3. Roczna strategia kluczy](./3-annual-key-strategy-explained.en.md): kompromisy związane z długoterminową rotacją kluczy.
- [`CONTRIBUTING.md`](../CONTRIBUTING.md): jak opublikować klucz po wybraniu konwencji UID.
