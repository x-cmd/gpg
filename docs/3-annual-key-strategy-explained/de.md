---
x-title: "Jahresschlüssel-Strategie — Design-Erkundung"
x-desc: "Ein Design, das das x-cmd-Team erwägt: die Aufteilung in zwei Schlüssel (Community + Jahresschlüssel), warum kryptografisch „kein Ablauf“, aber operativ „jährliche Rotation“, und der Lebenszyklus aus Neupaketierung / Neusignierung für Nutzer, die ein älteres Artefakt mit dem Schlüssel des laufenden Jahres neu signiert benötigen. **Nur explorativ — noch nicht implementiert.**"
x-sidebar: "Jahresschlüssel-Strategie — Design-Erkundung"
x-keywords: "Jahresschlüssel, Enterprise, Lieferkette, kein Ablauf, Rotation, Neupaketierung, Neusignierung, LTS, jährliche Isolation, key-2026, Design-Erkundung"
x-json-ld:
  '@context': https://schema.org
  '@graph':
    - '@type': TechArticle
      headline: "Jahresschlüssel-Strategie — Design-Erkundung"
      inLanguage: 'de'
      about: "x-cmd-Schlüsselstrategie für die Lieferkette, in Erkundung"
---

# Jahresschlüssel-Strategie — Entwurfsanalyse

> **Status: explorativ.** Zum Zeitpunkt der Erstellung dieses Textes hat das x-cmd-Team noch keine Release-Pipeline mit mehreren Schlüsseln eingeführt. Dieser Artikel geht ein *Kandidaten*-Design durch — wie die Aufteilung in zwei Schlüssel aussähe, warum die Form „kryptografisch kein Ablauf, operativ jährliche Rotation“ vertretbar ist und wie der Lebenszyklus aus Neupaketieren und Neusignieren funktionieren würde — und versteht sich als Analyse, nicht als Beschreibung dessen, was heute in Produktion läuft. Lies den Rest des Artikels als „Wenn wir dieses Design übernähmen, würde es sich so verhalten und diese Abwägungen mit sich bringen“.

Das Kandidaten-Design hat zwei Teile, die auf den ersten Blick ungewöhnlich wirken: zwei veröffentlichte Schlüssel statt einem, wobei einer davon jedes Kalenderjahr rotiert wird, kryptografisch aber nie abläuft. Dieser Artikel ist die ausführliche Analyse. Er erklärt, warum das Design diese Form hätte, wogegen jede Designentscheidung schützt und wo die bewusst gelassenen Lücken lägen.

## Das Zwei-Schlüssel-Modell (Kandidat)

In diesem Design würde jedes Release zwei signierte Artefakte ausliefern:

| Artefakt                          | Signiert von      | Zweck                                                                |
| ---                               | ---               | ---                                                                  |
| `x-cmd.rpm` / `x-cmd.deb`         | Schlüssel `official` | Community-Edition. Einmal importieren, jedes künftige Upgrade wird still verifiziert. |
| `x-cmd-annual-<year>.rpm` / `.deb`| Schlüssel `key-<year>` | Compliance-Edition. Jährliche Isolation für Audits im Finanz- und Behördenumfeld. |

Beide Schlüssel lägen in diesem Repo unter `keyring/`, beide in `index.tsv` dokumentiert, beide in `keyring/keyring.asc` zusammengefasst. Das Design sieht vor, beide zu veröffentlichen, weil die zwei Zielgruppen unterschiedliche Bedrohungsmodelle und operative Randbedingungen haben — beides in einen einzigen Schlüssel zu packen, würde eine Gruppe zwingen, die Kompromisse der anderen mitzutragen.

Die Community-Edition wäre auf **reibungslose Upgrades** optimiert. Ein Nutzer installiert das Paket einmal, der Hauptschlüssel wird importiert, und jedes folgende Paket — einschließlich Sicherheitspatches, Point-Releases und Versionssprüngen — wird ohne jedes Zutun still verifiziert. Es gäbe keine Pflichtübung „erneuere jedes Jahr deinen Schlüssel“ und keinen kalendergebundenen Moment, an dem ein unbeaufsichtigter Host plötzlich an Signaturprüfungen scheitert.

Die Jahres-Edition wäre auf **strikte Auditierbarkeit von Jahr zu Jahr** optimiert. Ein Finanz- oder Behördenteam muss sagen können: „Alles, was wir 2026 ausgerollt haben, wurde mit dem Isolationsschlüssel 2026 signiert, und dieser Schlüssel hat nie etwas aus 2025 oder 2027 signiert.“ Der Preis ist eine Schlüsselrotation pro Jahr; der Nutzen ist ein sauberer Audit-Trail je Jahr.

## Kryptografisch „kein Ablauf“, operativ „jährlich“

Am stärksten widerspricht der Intuition beim Design das Ablaufdatum des Jahresschlüssels: Er hätte **keines**. Kryptografisch wäre der private Schlüssel so eingestellt, dass er nie abläuft. Operativ würde er so behandelt, als wäre er abgelaufen — der private Schlüssel `key-2026` signiert nur Artefakte aus 2026, zum Jahreswechsel wird die private Hälfte „versiegelt“ (für neue Signaturen unbrauchbar gemacht), und `key-2027` übernimmt.

Dahinter stehen zwei gegenläufige Kräfte:

### Kryptografische Hygiene verlangt ein hartes Ablaufdatum

Gängige GPG-Praxis ist, dem Schlüssel ein Ablaufdatum zu geben, damit der Schaden im schlimmsten Fall einer Kompromittierung zeitlich begrenzt ist. Nach dem Ablauf kann selbst ein Angreifer im Besitz des privaten Schlüssels keine Signaturen mehr fälschen, die Clients akzeptieren (vorausgesetzt, der Client prüft den Ablauf).

### Der Betrieb hasst harte Abläufe in der Produktion

In einer Enterprise-Umgebung schafft ein hartes Ablaufdatum eine harte SLA-Grenze. In dem Moment, in dem der Schlüssel abläuft, schlägt auf jedem Host mit einem damit signierten Artefakt `gpg --verify` bei routinemäßigen Sicherheitsscans fehl — sogar auf Hosts, die gerade mitten im Upgrade oder Rollback stecken oder einfach unbeaufsichtigt sind. Ein „Schlüssel abgelaufen“-Alarm sonntags um 2 Uhr nachts in einer unbeaufsichtigten Produktionsumgebung ist ein Bereitschaftseinsatz mit Ansage und ein Streit um Service-Gutschriften, der nur darauf wartet, eröffnet zu werden.

### Der erwogene Kompromiss

Das Design nimmt das Beste aus beiden Welten: **kein kryptografischer Ablauf, strikte operative Isolation**. Der private Schlüssel `key-2026` würde technisch nie ablaufen; Clients, deren installierte Artefakte den Wechsel 2026 → 2027 überspannen, würden weiterhin beide verifizieren. Die private Hälfte wird aber zum Jahresende physisch versiegelt, sodass sie nichts Neues signieren kann, und ein frischer `key-2027` übernimmt die Artefakte für 2027. Jeder jahresgebundene Audit-Trail bleibt sauber, weil kein Artefakt mit beiden Schlüsseln signiert ist.

Nutzer würden Artefakte über die Rotation hinweg verifizieren, ohne je auf den Fehler „Schlüssel abgelaufen“ zu stoßen, während jedes jahresgebundene Audit-Log eindeutig zeigt, welcher Schlüssel was signiert hat.

## Warum nicht 398 / 397 / 380 Tage

Diese Zahlen — besonders 398 — stammen aus dem Ökosystem der Web-PKI (SSL/TLS-Zertifikate). Das CA/Browser Forum hat die Laufzeiten öffentlicher TLS-Zertifikate im Lauf von 2026 auf unter 200 Tage verkürzt. Code-Signing ist ein eigenes Ökosystem und nicht an diesen Zeitplan gebunden, doch die alte Zahl 398 im Code-Signing-Kontext wiederzuverwenden, liest sich wie Copy-Paste aus dem falschen Standard. Ein aufmerksamer Security-Reviewer würde die Bewertung der gesamten Sicherheitslage so lesen: „Das Team versteht nicht, welche Standards wofür gelten“.

Eine saubere Grenze je Kalenderjahr (`365 days` im Geschäftssinn, kryptografisch „kein Ablauf“) wirkt bewusst und gewollt. Sie passt auch dazu, wie Beschaffungsteams im Finanz- und Behördenumfeld ihre jährlichen Audit-Zyklen ohnehin strukturieren — die technische Rotation fällt mit dem Geschäftsjahr zusammen, wodurch sie sich auch nicht technischen Stakeholdern erklären lässt.

## Alte Schlüssel bleiben nach der Rotation verfügbar

Entfernt die Automatisierung eines Nutzers den alten Jahresschlüssel zum Jahreswechsel, scheitert jeder Host mit einem installierten älteren Artefakt an seinen eigenen täglichen Signaturscans („signed-by-key unknown“), und aus einem routinemäßigen Sicherheitsscan wird ein Produktionsausfall.

Die neutrale Haltung des Designs: Das Repo veröffentlicht sowohl den aktuellen Schlüssel (in `keyring/`) als auch jeden historischen Jahresschlüssel (in `keyring/archive/`). Nutzer können Artefakte über die Rotation hinweg verifizieren, ohne je auf den Fehler „Schlüssel fehlt“ zu stoßen. Diese Autonomie überlassen wir dem Nutzer — die Rolle des Teams endet bei „die Bytes verfügbar machen“; über die lokale Richtlinie entscheidet der Betreiber.

Verlangt ein bestimmtes Compliance-Regime, historische Schlüssel irgendwann zu entfernen, entscheidet das der Betreiber auf seinen eigenen Hosts — das Team bezieht dazu keine Position. Das Thema „unvereinbar mit deiner Compliance“ liegt bei dem Betreiber, der die Entscheidung getroffen hat.

## Lebenszyklus aus Neupaketieren und Neusignieren (in Erwägung)

Ein Enterprise-Kunde will 2027 ein Artefakt aus der Zeit um 2025 installieren. Die ursprüngliche Signatur des Artefakts stammt von `key-2025`, den der Kunde importiert haben kann oder auch nicht. Selbst wenn er vorhanden ist, will der Kunde das Artefakt vielleicht unter `key-2027` neu signiert haben, damit sein Audit-Log für 2027 sauber ist.

Das Design unterstützt das über den **Lebenszyklus aus Neupaketieren und Neusignieren**: Ein älteres Artefakt kann mit dem Schlüssel des laufenden Jahres neu signiert werden, ohne die Upstream-Binärdatei neu zu kompilieren oder zu verändern. Der CI-Workflow würde `rpmsign --addsign` auf das vorhandene Release-Asset anwenden, um einen neuen Signatur-Header aufzubringen; die Bytes im Paket bleiben unverändert. Das neu signierte Paket würde als neues Artefakt veröffentlicht, und beide Versionen (ursprünglich mit key-2025 signiert, neu mit key-2027 signiert) bleiben in der Release-Historie.

### Neusignieren auf Anfrage

Neu signierte ältere Builds würden öffentlich neben den ursprünglich signierten Versionen gehostet, sodass Nutzer wählen können, was zu den importierten Schlüsseln passt.

Das Team würde nicht in jedem Release-Zyklus proaktiv jedes historische Artefakt neu signieren. Jeder kann jedes historische Artefakt mit dem entsprechenden historischen Schlüssel aus `keyring/archive/` verifizieren — das ist der GPG-Standard und erfordert kein Zutun des Teams. Kunden, die möchten, dass das Team die Arbeit des Neusignierens übernimmt, können über die Support-Kanäle des Teams das Neusignieren bestimmter Artefakte anfragen; ob und wie schnell eine bestimmte Neusignierung erfolgt, hängt von der Wartungsbeziehung zu diesem Kunden ab.

## Wie sich das auf `index.tsv` abbilden *würde* (illustrativ)

Das Zwei-Schlüssel-Design würde vollständig im Manifest des Repos leben. **Die folgende Tabelle dient nur der Veranschaulichung — solche Zeilen gibt es derzeit nicht in `index.tsv`.** Sie zeigt, wie das Schema aussähe, wenn das Team das Design übernähme:

```tsv
handle          uid              fingerprint    created     purpose
official        <uid>            <fingerprint>  <date>      release-signing,package-signing
key-2026        <uid>            <fingerprint>  <date>      package-signing-yearly
key-2027        <uid>            <fingerprint>  <date>      package-signing-yearly
```

In diesem Design würden `key-2025` und frühere Jahre nach der Rotation nach `keyring/archive/` wandern.

Ein Nutzer, der `x-cmd-annual-2026.rpm` verifizieren will:

```sh
# Pull the 2026 annual key directly
curl -fsSL https://raw.githubusercontent.com/x-cmd/gpg/main/keyring/key-2026.asc \
  | gpg --import

# Confirm the fingerprint matches index.tsv
awk -F'\t' '$1=="key-2026" { print $3 }' index.tsv

# Verify the package
rpm -K x-cmd-annual-2026.rpm
```

Ein Nutzer, der sowohl `x-cmd.rpm` (Community) als auch `x-cmd-annual-2026.rpm` (Compliance) verifizieren will:

```sh
# Pull both keys via the aggregate
curl -fsSL https://raw.githubusercontent.com/x-cmd/gpg/main/keyring/keyring.asc \
  | gpg --import

# Verify both packages
rpm -K x-cmd.rpm
rpm -K x-cmd-annual-2026.rpm
```

## Was du als Nächstes lesen solltest

- [5. Einen Schlüssel prüfen](./1-what-is-gpg-and-how-do-i-use-it.en.md) — das Rezept in drei Schritten: holen → importieren → vergleichen, mit Hinweisen auf die Fallstricke Verwechslungsschlüssel und CDN-Cache.
- [6. Drei Wege zum Bezug des Schlüsselbunds](./1-what-is-gpg-and-how-do-i-use-it.en.md) — rohes curl, `x gpg` und die Weiterleitung GitHub-Pages-via-x-cmd.com.
- [7. Ein RPM mit GPG signieren](./2-publishing-your-own-gpg-keyring.md) — das praktische `rpmsign`-Tutorial, das der oben beschriebene Lebenszyklus aus Neupaketieren und Neusignieren zur Release-Zeit aufrufen würde.
