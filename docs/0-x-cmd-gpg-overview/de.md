---
x-title: "x-cmd/gpg — Überblick"
x-desc: "Der öffentliche GPG-Keyring des x-cmd-Teams – Zusammenfassung auf einer Seite mit Links zu den ausführlichen Artikeln unten."
x-sidebar: "Überblick über x-cmd/gpg"
x-keywords: "x-cmd, gpg, öffentlicher Schlüssel, Vertrauensanker, Lieferkette, Signaturprüfung, Keyring"
x-json-ld:
  '@context': https://schema.org
  '@graph':
    - '@type': TechArticle
      headline: "x-cmd/gpg — der Team-Keyring"
      inLanguage: 'de'
      about: "GPG-Keyring des x-cmd-Teams"
---

# x-cmd/gpg — der Schlüsselbund des Teams

> Die maßgebliche, einzige verbindliche Liste (Single Source of Truth) der öffentlichen GPG-Schlüssel des x-cmd-Kernteams. **Lade direkt aus diesem Repo** — jedes Byte, das von einer anderen Domain ausgeliefert wird, ist nicht vertrauenswürdig. Die Klausel zur Weiterverteilung über Proxys und die Begründung des Trust Anchors findest du in [`LICENSE`](../LICENSE).

Diese Seite ist die einseitige Zusammenfassung. Die Artikel unten gehen dem *Warum* und *Wie* auf den Grund — was ein GPG-Trust-Anchor ist, wie der Schlüsselbund veröffentlicht wird, wie du `index.tsv` liest, warum das Team sowohl einen Community-Schlüssel als auch einen jährlichen Enterprise-Schlüssel veröffentlicht, wie du einen Fingerprint prüfst und die drei Wege, an die Bytes zu kommen.

## Die aktuellen Schlüssel

| Handle | UID | Fingerprint | Erstellt | Zweck |
| --- | --- | --- | --- | --- |
| _(noch keine Schlüssel veröffentlicht — siehe_ [`CONTRIBUTING.md`](../CONTRIBUTING.md)_)_ | | | | |

Die Live-Tabelle erzeugt das Team bei jedem Release-Commit neu aus [`index.tsv`](../index.tsv). Pinne den **Fingerprint**, nicht das Handle — Handles können über Rotationen hinweg wiederverwendet werden, Fingerprints nicht.

## Zwei veröffentlichte Schlüssel pro Team (FAQ Q4) — *Entwurfskandidat*

Ein Schlüsseldesign für die Supply Chain, das das x-cmd-Team in Erwägung zieht, veröffentlicht zwei Signaturschlüssel mit jeweils unterschiedlicher operativer Rolle. **Zum Zeitpunkt der Erstellung dieses Textes existieren keine solchen Schlüssel in `index.tsv`** — dieser Abschnitt beschreibt einen *Entwurfskandidaten*, nicht den aktuellen Stand.

- **Community-Schlüssel** — würde das Standard-Community-Paket (`x-cmd.rpm` / `x-cmd.deb`) signieren. Einmal importieren, und jedes künftige Upgrade wird verifiziert.
- **Jahresschlüssel (`key-<year>`)** — würde das jahresbezogene Compliance-Paket (`x-cmd-annual-<year>.rpm`) signieren. Strikte Trennung von Jahr zu Jahr für Audits bei Beschaffungen im Finanz- und Behördenumfeld.

In diesem Entwurfskandidaten lägen beide Schlüssel in diesem Repo unter [`keyring/`](../keyring/), zusammengefasst in [`keyring/keyring.asc`](../keyring/keyring.asc). Die vollständige Begründung — warum diese Aufteilung, warum kryptografisch „kein Ablauf“, operativ aber „jährliche Rotation“, der Lebenszyklus aus Neupaketieren und Neusignieren — steht in [4. Jahresschlüssel-Strategie — Entwurfsanalyse](./3-annual-key-strategy-explained.en.md).

## So beziehst du die Schlüssel (drei Wege)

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

**Lade direkt von GitHub. Leite nicht** über ein CDN, einen Reverse-Proxy oder einen Caching-Dienst — siehe [`LICENSE`](../LICENSE) für die Klausel zur Weiterverteilung über Proxys.

## Weiterlesen

- [1. Warum es x-cmd/gpg gibt](./1-what-is-gpg-and-how-do-i-use-it.en.md) — das Supply-Chain-Problem, das dieses Repo löst
- [2. Wie der Schlüsselbund veröffentlicht wird](./2-publishing-your-own-gpg-keyring.md) — die teaminterne Pipeline vom frischen `gpg --export` bis zur Zeile in `index.tsv`
- [3. Den Schlüsselkatalog lesen](./1-what-is-gpg-and-how-do-i-use-it.en.md) — jede Spalte von `index.tsv`, die Mathematik hinter Fingerprints, warum man Fingerprints pinnt
- [4. Jahresschlüssel-Strategie erklärt](./3-annual-key-strategy-explained.en.md) — die Langfassung von FAQ Q4–Q8
- [5. Einen Schlüssel prüfen](./1-what-is-gpg-and-how-do-i-use-it.en.md) — das Rezept in drei Schritten: holen → importieren → vergleichen
- [6. Drei Wege zum Bezug des Schlüsselbunds](./1-what-is-gpg-and-how-do-i-use-it.en.md) — rohes curl, `x gpg` und die Weiterleitung GitHub-Pages-via-x-cmd.com

Die technische Referenz (Dateistruktur, Schema, CI) steht in [`CONTRIBUTING.md`](../CONTRIBUTING.md). Rezepte für KI-Agenten und die Kurzreferenz für die Befehlszeile findest du in [`SKILL.md`](../SKILL.md).
