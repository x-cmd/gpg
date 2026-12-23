---
x-title: "Wie x-cmd/gpg unsere Nutzer schützt – und wie Sie es verwenden"
x-desc: "Wie der GPG-Keyring des x-cmd-Teams Endnutzer vor Supply-Chain-Angriffen schützt und wie Sie diese Schlüssel konkret nutzen – ein signiertes Paket installieren, ein Release prüfen, einen Fingerprint anhand einer unabhängigen Referenz pinnen."
x-sidebar: "Wie x-cmd/gpg unsere Nutzer schützt"
x-keywords: "gpg, was ist gpg, gpg tutorial, öffentlicher Schlüssel, privater Schlüssel, gpg key, gpg signatur, gpg verify, gpg import, x gpg, Endnutzer, Lieferkette, Vertrauensanker"
x-json-ld:
  '@context': https://schema.org
  '@graph':
    - '@type': TechArticle
      headline: "Wie x-cmd/gpg unsere Nutzer schützt – und wie Sie es verwenden"
      inLanguage: 'de'
      about: "Wie x-cmd/gpg Endnutzer schützt und wie diese den Keyring nutzen"
---

# Wie x-cmd/gpg unsere Nutzer schützt — und wie du es verwendest

Mit diesem Schlüsselbund-Repo will das x-cmd-Team sicherstellen, dass du beim Installieren von x-cmd auf deinem Rechner einen kryptografischen Beweis dafür hast, dass die Bytes von uns stammen und nicht von einem Hochstapler. Dieser Artikel zeigt dir, *wie wir dich schützen* (wie das Vertrauensmodell aussieht, wozu sich das Team verpflichtet) und *wie du es tatsächlich nutzt* (ein signiertes Paket installieren, ein Release verifizieren, einen Fingerprint gegen eine unabhängige Referenz pinnen).

Der Artikel setzt Linux/macOS mit installiertem `gpg` (oder `gpg2`) voraus. Die meisten Distributionen liefern es standardmäßig mit; falls deine das nicht tut: `dnf install gnupg2` / `apt install gnupg2`.

## Wie wir dich schützen

Das Vertrauensmodell ist bewusst klein und explizit. Drei Dinge zusammen machen das System sicher:

1. **Das Repo ist die maßgebliche Quelle.** Dieses Repository ist der einzige Ort, an dem das Team den Schlüsselbund pflegt. Wir betreiben keinen eigenen Keyserver und verteilen nicht über CDNs. Jedes Byte der öffentlichen Schlüssel stammt aus diesem Repo.
2. **Nutzer laden per HTTPS von einer Domain, die wir kontrollieren.** `https://raw.githubusercontent.com/x-cmd/gpg/...` und `https://x-cmd.com/gpg/...` sind die einzigen beiden Kanäle, die das Team unterstützt. Beide liefern dieselben Bytes — der erste ist die Quelle, der zweite eine Darstellungsschicht, die beim Deployment aus diesem Repo gebaut wird.
3. **Nutzer pinnen den Fingerprint gegen eine unabhängige Referenz.** Einen Schlüssel zu importieren reicht nicht — die Bytes könnten falsch sein. Der Fingerprint muss mit einer *unabhängigen* Quelle übereinstimmen (deinem eigenen Out-of-Band-Wissen, einer Referenz in `index.tsv`, der Website des Teams). Der Dreiwege-Vergleich — lokaler Schlüsselbund gegen `index.tsv` gegen Website des Teams — ist der tragende Schritt.

So sehen die Zusagen des Teams in der Praxis aus:

- **Nur das Team kann `keyring/` oder `index.tsv` ändern.** Externe Pull Requests werden ohne Merge geschlossen. Das ist ein Supply-Chain-Prinzip, keine Frage der Höflichkeit — ein PR, der einen echten Fingerprint gegen einen zum Verwechseln ähnlichen austauscht, ist ein Angriff, kein Beitrag.
- **Die Schlüsselrotation liegt in der Verantwortung des Teams.** Läuft ein Schlüssel ab oder wird rotiert, veröffentlicht das Team den neuen Schlüssel in diesem Repo und aktualisiert `index.tsv`. Der alte Schlüssel bleibt in `keyring/archive/` verfügbar, damit historische Verifikationen weiterhin erfolgreich sind.
- **In klarer Sprache dokumentiert, ohne Marketing.** Die Dokumentation erklärt, was wir tun und warum. Wenn du eine Lücke oder Verbesserungsmöglichkeit findest, eröffne ein Issue — wir freuen uns über Feedback.

Was wir *nicht* tun:

- **Wir pushen nicht zu keys.openpgpg.org oder keyserver.ubuntu.com.** Schlüssel werden über dieses Repo verteilt. Findest du unseren Schlüssel auf einem öffentlichen Keyserver, hat ihn jemand anderes dort abgelegt.
- **Wir autorisieren keine Mirrors oder CDN-Proxys von Dritten.** Lade direkt von `raw.githubusercontent.com` oder `x-cmd.com`. Die Klausel zur Weiterverteilung über Proxys steht im Footer der LICENSE.
- **Wir geben nicht vor, ob du alte Schlüssel auf deinem Host behalten solltest.** Das entscheidet der Nutzer selbst; die Philosophie dahinter findest du in [5. Sigstore, Cosign und doppeltes Signieren](./5-sigstore-cosign-and-double-signing.en.md).

## Was ist GPG, kurz erklärt

**GPG** (GNU Privacy Guard) ist ein Open-Source-Verschlüsselungsprogramm, das den Standard **OpenPGP** implementiert. Es führt die kryptografischen Operationen aus: verschlüsseln, entschlüsseln, Signaturen erzeugen, Signaturen verifizieren. Es ist das Programm.

Ein **GPG-Schlüssel** sind die Zugangsdaten, mit denen das Programm arbeitet — ein Schlüsselpaar aus einem **öffentlichen Schlüssel** (darf geteilt werden) und einem **privaten Schlüssel** (muss geheim bleiben). Der öffentliche Schlüssel verifiziert Signaturen, die mit dem passenden privaten Schlüssel erstellt wurden; mit dem privaten Schlüssel wird signiert.

Wenn du dir nur eines aus diesem Artikel merkst, dann das: **Ein Fingerprint ist die kryptografische Identität eines Schlüssels**. Es ist die 40 Zeichen lange Hex-Zeichenkette (z. B. `4E1C1B9E5C5F0A2D7B3C...`), die du siehst, wenn du `gpg --list-keys --fingerprint` ausführst. Zwei Schlüssel mit demselben Fingerprint sind per Definition derselbe Schlüssel — eine andere Quelle für Identität gibt es nicht. Wenn du den richtigen Fingerprint pinnst, hast du den richtigen Schlüssel gepinnt.

## Typische Szenarien für Endnutzer

### Szenario 1: ein signiertes Paket installieren

Die meisten Linux-Paketmanager (`dnf`, `apt`, `zypper`, `pacman`) prüfen GPG-Signaturen automatisch. Der typische Ablauf:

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

Überspringst du den Import, verweigert der Paketmanager die Installation oder warnt vor einer nicht vertrauenswürdigen Signatur. Das ist Absicht — unsignierte Pakete sind ein Supply-Chain-Risiko.

### Szenario 2: ein heruntergeladenes Artefakt manuell verifizieren

Tarballs, Source-Releases oder andere Artefakte, die nicht vom Paketmanager verwaltet werden, verifizierst du von Hand:

```sh
# Pull the team's keyring and import it
curl -fsSL https://raw.githubusercontent.com/x-cmd/gpg/main/keyring/keyring.asc \
  | gpg --import

# Verify the signature
gpg --verify x-cmd-1.2.3.tar.gz.asc x-cmd-1.2.3.tar.gz

# Output should end with "Good signature from ..."
```

Lautet die Ausgabe `BAD signature`, **halte an und untersuche das, bevor du der Datei vertraust**. Die Bytes entsprechen nicht dem, was das Team signiert hat.

### Szenario 3: den Fingerprint mit einer unabhängigen Referenz abgleichen

Einen Schlüssel zu importieren reicht nicht — du musst auch prüfen, ob der Fingerprint mit dem übereinstimmt, was eine unabhängige Quelle angibt. Das x-cmd-Repo veröffentlicht den Fingerprint des Teams in [`index.tsv`](../index.tsv); gleiche ihn nach dem Import ab:

```sh
# After `gpg --import`, list the fingerprint
gpg --list-keys --with-colons x-cmd \
  | awk -F: '/^fpr:/{print $10}'
# Compare to the fingerprint in index.tsv
curl -fsSL https://raw.githubusercontent.com/x-cmd/gpg/main/index.tsv \
  | awk -F'\t' 'NR > 1 {print $3}'
```

Stimmen sie überein, sind die Bytes, die du erhalten hast, die vom Team veröffentlichten. Stimmen sie nicht überein, **halte an** — du hast möglicherweise aus einer anderen Quelle geladen, als du dachtest.

### Szenario 4: das Shell-Modul `x gpg` verwenden

Wenn du `x` (das x-cmd-Shell-Framework) installiert hast, kapselt das Modul `x gpg` den manuellen Ablauf mit Caching und Fingerprint-Abgleich:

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

`x gpg` liegt in `mod/gpg/` von `x-cmd/x-cmd` — klein genug, um es vollständig zu auditieren, falls du das Tool selbst prüfen willst.

## Drei Wege, den Schlüsselbund zu holen

Es gibt drei offizielle Wege zu den Bytes des Team-Schlüsselbunds. Alle liefern dieselben Bytes.

**Weg 1 — Direkt per curl von GitHub.** Am schnellsten, ohne Abhängigkeiten, funktioniert überall.

```sh
curl -fsSL https://raw.githubusercontent.com/x-cmd/gpg/main/keyring/keyring.asc \
  | gpg --import
```

**Weg 2 — Shell-Modul `x gpg`.** Ergänzt Caching und Fingerprint-Abgleich.

```sh
x gpg import
```

**Weg 3 — `https://x-cmd.com/gpg/`.** Eine Darstellungsschicht mit kurzen URLs, die beim Deployment aus diesem GitHub-Repo gebaut wird. Praktisch für kurze URLs wie `rpm --import https://x-cmd.com`.

```sh
sudo rpm --import https://x-cmd.com
```

**Leite nicht** über ein CDN, einen Reverse-Proxy oder einen Caching-Dienst von Dritten (jsdelivr, gcore, statically usw.). Ein Proxy kann Bytes von vor einigen Minuten ausliefern — auch Bytes aus der Zeit vor einer Schlüsselrotation — und deine Fingerprint-Prüfung besteht trotzdem mit diesen veralteten Bytes. Die Begründung des Trust Anchors steht im Footer der LICENSE.

## Häufige Fallstricke

### „Public key not found“ bei der Installation

In der rpm-Datenbank deines Systems fehlt der öffentliche Schlüssel des Teams. Importiere ihn (Szenario 1 oben).

### Der CDN-Cache

Die häufigste Art, unbemerkt einen veralteten Schlüssel zu importieren. Lade jedes Mal direkt von GitHub, ohne Zwischenstation.

### Der zum Verwechseln ähnliche Schlüssel

Ein Angreifer erstellt einen Schlüssel mit einer UID, die der des Teams entspricht (gleicher Name, gleiche E-Mail), aber mit anderem Fingerprint. Du führst `gpg --search-keys <email>` auf einem öffentlichen Keyserver aus, siehst eine passende UID und importierst — ohne den Fingerprint zu prüfen. **Suche nie auf Keyservern nach dem Schlüssel eines bekannten Teams.** Hole ihn direkt aus diesem Repo. Pinne den Fingerprint.

### Die Wiederverwendung des Handles

Nach einer Rotation übernimmt der neue Schlüssel dasselbe Handle. Deine Werkzeuge pinnen „den offiziellen Schlüssel“ — aber die Bytefolge hat sich geändert. **Pinne immer den Fingerprint, nicht das Handle.**

### Die kurze Key-ID

Manche Rezepte pinnen die kurze 32-Bit-Key-ID (`0xDEADBEEF`). Die Kürzung von 160 Bit auf 32 Bit lässt sich in der Praxis aushebeln — ein Angreifer kann einen Schlüssel erzeugen, dessen gekürzte Kurz-ID der eines Ziels entspricht. Verwende die kurze Key-ID nicht zum Pinnen. **Verwende immer den vollständigen Fingerprint mit 40 Zeichen.**

## Trust on First Use

Wenn du keine unabhängige Referenz als Quelle der Wahrheit erreichst (z. B. kommst du nicht an `x-cmd.com` oder kannst nicht mit `index.tsv` vergleichen), bleibt dir nur, „den Bytes zu vertrauen, die GitHub ausliefert“. Für die meisten Anwendungsfälle ist das in Ordnung — das GitHub-Zertifikat bindet `https://your.tld` an die Zertifizierungsstelle von GitHub, die im Trust Store deines Betriebssystems liegt.

Gehört „GitHub liefert falsche Bytes aus“ zu deinem Bedrohungsmodell, brauchst du eine Out-of-Band-Verifikation — typischerweise eine signierte Nachricht aus anderen Kanälen des Teams, die einen neuen Fingerprint bestätigt. Solche Nachrichten veröffentlicht das Team bei Übergängen.

## Wo du weiterlesen kannst

- [3. Jahresschlüssel-Strategie](./3-annual-key-strategy-explained.en.md) — die langfristige Strategie des Teams zur GPG-Schlüsselrotation (Community-Hauptschlüssel + jährlicher Isolationsschlüssel).
- [4. Namenskonventionen für GPG-UIDs](./4-gpg-uid-naming-conventions.en.md) — ™/® in der UID, der Fingerprint als Anker.
- [5. Sigstore, Cosign und doppeltes Signieren](./5-sigstore-cosign-and-double-signing.en.md) — die moderne Alternative für Cloud-native Supply Chains und die Argumente dafür, mit beiden zu signieren.
