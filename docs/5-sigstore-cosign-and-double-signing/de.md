---
x-title: "Sigstore, Cosign und Doppelsignierung"
x-desc: "Ein einziger, umfassender Artikel zu Sigstore — was Sigstore ist, was Cosign ist, wie Fulcio und Rekor zusammenspielen; Endnutzer-Szenarien zur Verifikation von mit Sigstore signierten Artefakten; Vergleich mit GPG; die Unterscheidung beim vorinstitutionellen Vertrauen; die Strategie der Doppelsignierung und wann sie sich lohnt. **Projektunabhängig; explorativ.**"
x-sidebar: "Sigstore, Cosign und Doppelsignierung"
x-keywords: "sigstore, cosign, fulcio, rekor, transparency log, keyless signing, oci, container, slsa, supply chain, gpg vs sigstore, double-signing, dual signing, cncf, cosign verify, end user"
x-json-ld:
  '@context': https://schema.org
  '@graph':
    - '@type': TechArticle
      headline: "Sigstore, Cosign und doppeltes Signieren"
      inLanguage: 'de'
      about: "Sigstore-/Cosign-Ökosystem, Vergleich mit GPG und doppeltes Signieren"
---

# Sigstore, Cosign und Doppelsignaturen

2026 prägen zwei unterschiedliche Signaturparadigmen die Sicherheit der Software-Lieferkette. **GPG** ist seit den 1990er-Jahren der De-facto-Standard für das Signieren von Software; **Sigstore** ist ein jüngeres Ökosystem (seit 2021), in dessen Zentrum die *Keyless*-Signierung steht, gestützt auf einen OIDC-Identitätsanbieter und ein öffentliches Transparenzlog. Dies ist der zusammengeführte Artikel zu Sigstore: ein Rundgang durch das Ökosystem (Cosign / Fulcio / Rekor), Verifikationsszenarien für Endanwender, der Vergleich mit GPG, die Besonderheit des vorinstitutionellen Vertrauens und die Strategie der Doppelsignatur.

> **Status: Sondierung.** Zum Zeitpunkt der Erstellung hat das x-cmd-Team keinen der beiden Ansätze für das tatsächliche Signieren von Releases eingeführt.

## Endanwender-Szenarien: mit Sigstore signierte Artefakte verifizieren

Wenn Sie als Endanwender ein mit Sigstore signiertes Artefakt verifizieren (ein OCI-Container-Image, einen Blob mit beiliegender Ausgabe von `cosign sign-blob` usw.), sieht der typische Ablauf so aus:

### Szenario A: ein Container-Image verifizieren

```sh
# Install cosign (https://docs.sigstore.dev/cosign/installation/)
# Then:
cosign verify --keyless \
  ghcr.io/example/app:v1.2.3 \
  --certificate-identity-regexp '^https://github.com/example/.*$' \
  --certificate-oidc-issuer 'https://token.actions.githubusercontent.com'
```

Damit wird geprüft, dass:

1. Die Signatur mit einem von Fulcio ausgestellten Zertifikat mit dem erwarteten OIDC-Issuer (hier GitHub Actions) erzeugt wurde.
2. Die Identität im Zertifikat dem erwarteten Muster entspricht (hier alles unter `github.com/example/`).
3. Die Signatur mit einem gültigen Inclusion Proof in Rekor verzeichnet ist.
4. Der Digest des Images mit dem signierten Digest übereinstimmt.

Die erwartete Ausgabe endet mit `Verified OK`. Alles andere – `FAILED to verify`, eine unerwartete OIDC-Identität – bedeutet: abbrechen und der Sache nachgehen.

### Szenario B: einen Blob mit Detached Signature, Zertifikat und Bundle verifizieren

Bei Artefakten, die keine Container-Images sind (ein RPM, ein Release-Tarball, ein Binary), liefert der Herausgeber die Signatur üblicherweise als drei separate Dateien zusammen mit dem Artefakt aus:

```text
package.rpm        ← the artifact
package.rpm.sig    ← the signature (binary or base64)
package.rpm.cert   ← the Fulcio certificate
package.rpm.bundle ← the Rekor inclusion proof
```

Verifikation:

```sh
cosign verify-blob \
  --signature package.rpm.sig \
  --certificate package.rpm.cert \
  --bundle package.rpm.bundle \
  --certificate-identity your-identity \
  --certificate-oidc-issuer https://your-idp/ \
  package.rpm
```

Die erwartete Ausgabe endet mit `Verified OK`.

### Szenario C: die OIDC-Identität gegenprüfen

Die OIDC-Identität ist das Wichtigste, was Sie prüfen müssen – sie ist bei Sigstore das kryptografische Gegenstück zur „Unterschrift“ des Herausgebers. Eine typische CI-Signaturidentität:

```text
https://github.com/example/app/.github/workflows/release.yml@refs/tags/v1.2.3
```

Der Herausgeber teilt Ihnen mit, was Sie zu erwarten haben; genau diesen Wert legen Sie in `cosign verify` fest. Stimmt das Identitätsfeld des Zertifikats nicht überein, wurde die Signatur von etwas anderem erzeugt – womöglich von einem Angreifer, der in diesem Moment zufällig die Kontrolle über das OIDC-Konto hatte.

### Häufige Fallstricke (Endanwender)

- **Falscher Regex für die OIDC-Identität.** Ein zu lockeres Muster (`.*example.*`) akzeptiert mehr als beabsichtigt. Legen Sie sich gezielt auf den Workflow bzw. das Repo fest, dem Sie vertrauen.
- **Veraltete `--certificate-identity-regexp`.** Ändert der Herausgeber den Pfad der Workflow-Datei, passt der Regex nicht mehr. Aktualisieren Sie ihn bei jedem neuen Release.
- **Fehlendes Bundle.** Ohne `--bundle` greift cosign ersatzweise auf das öffentliche Rekor zu. Für Endanwender ist das in Ordnung, aber langsamer. Herausgeber, die Artefakte für den Offline-Einsatz ausliefern, sollten den Inclusion Proof im Bundle mitliefern.
- **Cosign mit Docker Content Trust verwechseln.** Es handelt sich um verschiedene Ökosysteme; `cosign verify` prüft keine `DOCKER_CONTENT_TRUST`-Signaturen und umgekehrt.

## Zusammenfassung in einem Absatz

**Sigstore** ist ein Projekt (ursprünglich von Google, heute ein Graduated-Projekt der CNCF unter dem Dach der Linux Foundation), das *Keyless*-Softwaresignierung bietet – kurzlebige, an OIDC-Identitäten gebundene Zertifikate, die in einem öffentlichen Append-only-Log verzeichnet werden, samt Werkzeugen zur Verifikation. **Cosign** ist das CLI-Tool von Sigstore zum Signieren und Verifizieren von Container-Images, Blobs, Attestierungen und ähnlichen Artefakten. **Fulcio** ist die Zertifizierungsstelle, die die kurzlebigen Signaturzertifikate ausstellt. **Rekor** ist das Transparenzlog, das jeden Signaturvorgang öffentlich festhält. Zusammen ermöglichen sie es einem Team, signierte Artefakte zu veröffentlichen, *ohne irgendeinen langlebigen privaten Schlüssel zu verwalten* – der Preis dafür: Die Signaturidentität ist in einem OIDC-Identitätsanbieter (typischerweise GitHub oder Google) verankert und nicht in einem Schlüssel, den das Team selbst besitzt.

## Die drei Bausteine

![cosign](https://repo.x-cmd.io/cosign.svg)

### Cosign – das CLI

Cosign ist das Werkzeug, mit dem Anwender arbeiten. Es erledigt zwei Aufgaben: **sign** (erzeugt eine Signatur, ein Zertifikat und einen Eintrag im Transparenzlog) und **verify** (prüft, ob eine Signatur von einer bestimmten Identität erzeugt wurde und in Rekor verzeichnet ist).

Typische Befehle:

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

`--keyless` ist 2026 der Standard – der ganze Sinn von Sigstore ist ja, dass Sie keinen langlebigen privaten Schlüssel benötigen.

### Fulcio – die Zertifizierungsstelle

Fulcio ist die CA, die die kurzlebigen Signaturzertifikate ausstellt. Wenn Sie `cosign sign --keyless` ausführen:

1. Cosign fordert bei Ihrem OIDC-Identitätsanbieter (typischerweise GitHub Actions oder `gh auth login`) ein OIDC-Identity-Token an – ein signiertes JWT, das besagt: „Ich bin Benutzer X in Organisation Y“.
2. Cosign sendet dieses Token an Fulcio.
3. Fulcio verifiziert das OIDC-Token und stellt dann ein X.509-Signaturzertifikat aus, das die OIDC-Identität (z. B. `https://github.com/example/.github/workflows/release.yml@refs/tags/v1.2.3`) an einen neuen, eigens für diesen Signaturvorgang erzeugten öffentlichen Schlüssel bindet.
4. Das Zertifikat läuft nach ~10 Minuten ab (Fulcio ist standardmäßig auf kurze Zertifikatslaufzeiten konfiguriert).
5. Cosign signiert das Artefakt mit dem zugehörigen privaten Schlüssel und verwirft diesen anschließend.

Das signierte Artefakt, die Signatur und das Zertifikat werden dann zur Protokollierung im Transparenzlog an Rekor gesendet.

### Rekor – das Transparenzlog

Rekor ist ein per Hash verketteter Append-only-Merkle-Baum aller Signaturvorgänge, die das Sigstore-Netzwerk verarbeitet hat. Bei jedem Signaturvorgang bündelt Cosign Signatur, Zertifikat und Artefakt-Hash und reicht sie als Rekor-Eintrag ein; Rekor liefert einen Inclusion Proof zurück, der den Eintrag an die Merkle-Root bindet.

Praktische Konsequenzen:

- Jeder Signaturvorgang ist **öffentlich** und **manipulationsevident**.
- Rekor wächst unbegrenzt; Full Nodes halten den gesamten Baum vor.
- Rekor wird vom Sigstore-Projekt betrieben; Clients kommunizieren mit einer öffentlichen Instanz unter `rekor.sigstore.dev`, können aber auch eine eigene betreiben.

### Ergänzende Werkzeuge

Eine Handvoll weiterer Werkzeuge rundet das Ökosystem ab:

- **gitsign** – signiert Git-Commits mit Sigstore (Cosign + Fulcio + Rekor) statt mit GPG. Ein Drop-in-Ersatz für `git commit -S`.
- **Integration von policy-controller / kyverno** – Kubernetes-Admission-Webhooks, die jedes mit Cosign signierte Image ablehnen, dessen Signatur sich nicht gegen die konfigurierte Identität verifizieren lässt.
- **SLSA Provenance** – Sigstore-Werkzeuge signieren und verifizieren neben Artefaktsignaturen häufig auch SLSA-Provenance-Attestierungen (in-toto).
- **Integration von The Update Framework (TUF)** – TUF-signierte Metadaten können mit Cosign signiert werden.

## Typischer Ablauf beim Signieren und Verifizieren

### Signieren (Seite des Herausgebers)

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

### Verifizieren (Seite der Nutzer)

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

Jeder Schritt lässt sich unabhängig überprüfen.

## Sigstore im Vergleich mit GPG

| Dimension                 | GPG (traditionell)                                              | Sigstore (Keyless)                                                  |
| ---                       | ---                                                            | ---                                                                  |
| **Kernmechanismus**        | Signieren mit einem langlebigen privaten Schlüssel; Verifizieren mit dem zugehörigen öffentlichen Schlüssel. | Signieren mit einem kurzlebigen, an eine OIDC-Identität gebundenen Zertifikat (~10 min); Verifizieren über die Zertifikatskette und den Eintrag im Transparenzlog. |
| **Aufwand für Credentials**     | Ein langlebiger privater Schlüssel, der erzeugt, verteilt, rotiert und geschützt werden muss. Leak = Risiko rückwirkender Fälschungen über die gesamte Lebensdauer des Schlüssels. | Kein langlebiger Schlüssel. Pro Signaturvorgang wird innerhalb des Signaturprozesses ein neues Schlüsselpaar erzeugt; der private Teil wird unmittelbar danach vernichtet. |
| **Vertrauensanker**            | Der öffentliche Schlüssel, übermittelt über einen vertrauenswürdigen Kanal (HTTPS von einer vom Team kontrollierten Domain), plus alles, was der Nutzer in seinen Keyring importiert. | Der OIDC-Identitätsanbieter (GitHub, Google usw.), der für die Signaturidentität bürgt, plus das Sigstore-Transparenzlog (Rekor), das jeden Signaturvorgang öffentlich festhält. |
| **Audit / Nichtabstreitbarkeit** | Schwach: Eine Signatur besagt „dieser Schlüssel hat dieses Artefakt signiert“, verrät aber nicht auf öffentlich überprüfbare Weise, wo oder wann. | Stark: Jede Signatur wird mit OIDC-Identität, Artefakt-Hash und Zeitstempel in Rekor gespiegelt. Jeder kann prüfen, wer was wann und mit welcher Identität signiert hat. |
| **Einbindung ins Ökosystem**         | Nativ bei RPM / DEB / Apt / Pacman. Die Verifikation ist in die Paketmanager auf Betriebssystemebene eingebaut. | Nativ bei OCI-Container-Images, Kubernetes-Admission-Controllern, npm-Paketen und GitHub-Actions-Attestierungen. Stand 2026 nur eingeschränkte Unterstützung durch Paketmanager auf Betriebssystemebene. |
| **Widerruf**            | Über das OpenPGP-Widerrufszertifikat möglich, die Verteilung des Widerrufs selbst ist jedoch ein manuell zu lösendes Problem. | Implizit: Zertifikate sind bewusst kurzlebig; der Widerruf erfolgt automatisch (kein neues Zertifikat = keine neue Signatur). |
| **Vertrauensbasis**      | Peer-to-Peer – jeder kann signieren, jeder kann pinnen; funktioniert für Einzelpersonen und vorinstitutionelle Projekte. | Institutionell – verankert in einem OIDC-Identitätsanbieter (GitHub, Google, …); setzt voraus, eine bekannte Entität zu sein. |

### Analyse des Vertrauensankers

**Die Vertrauenskette von GPG** verläuft über drei Ebenen:

1. Die Mathematik: die Gültigkeit der Signatur (immer gegeben, sofern das Schlüsselpaar nicht manipuliert wurde).
2. Der Schlüssel: die *konkreten Bytes* des öffentlichen Schlüssels, den der Nutzer importiert. Der Fingerprint ist ein 160-Bit-Commitment; wenn Sie die richtigen Bytes haben, sind Sie kryptografisch an denjenigen gebunden, der sie erzeugt hat.
3. Der Kanal: der Weg, auf dem der Nutzer diese Bytes erhalten hat. Hier sitzt das eigentliche Vertrauen – `https://x-cmd.com/gpg/`, signierte Release-Tarballs, ein per USB verifiziertes curl. Abwehr: dem Kanal vertrauen
+ Fingerprint-Pinning.

**Die Vertrauenskette von Sigstore** verläuft über:

1. Die Mathematik: die Gültigkeit der Signatur gegenüber dem kurzlebigen Zertifikat.
2. Das Zertifikat: ein von Fulcio ausgestelltes x.509-Zertifikat, das eine OIDC-Identität an einen für genau diesen Signaturvorgang erzeugten öffentlichen Schlüssel bindet.
3. Der Logeintrag: ein Rekor-Datensatz, der Zertifikat, Artefakt-Hash und OIDC-Identität in einem Merkle-Baum festschreibt, dessen Root regelmäßig veröffentlicht wird.

### Subjektives Vertrauen: GPG als vorinstitutioneller Mechanismus

Das Design von GPG hat eine Eigenschaft, die in technischen Vergleichen leicht untergeht: Es ist ein *vorinstitutioneller* Vertrauensmechanismus. Zwei Parteien können einen kryptografischen, vor Gericht verwertbaren Nachweis über Identität und Einigung schaffen, noch bevor eine von ihnen eine Person, eine juristische Person oder eine eingetragene Organisation ist.

Das funktioniert, weil die Vertrauenskette von GPG *Peer-to-Peer* ist – Sie vertrauen einem bestimmten Schlüssel, weil Sie sich dafür entschieden haben, nicht weil eine Institution für ihn gebürgt hat. Die Kette endet in Ihrem eigenen Urteil (subjektives Vertrauen), und sobald dieses Urteil festgehalten ist (z. B. indem Sie den Schlüssel in Ihren Keyring importiert haben), übernimmt die Mathematik.

Das Design von Sigstore endet dagegen bei einem *OIDC IdP* – typischerweise GitHub, Google oder Microsoft. Das sind institutionelle Akteure mit eigener Rechtspersönlichkeit. Eine Signaturidentität in Sigstore ist *jemand, für den zu bürgen der IdP sich bereit erklärt hat*. Das ist in den meisten kommerziellen Kontexten nützlich, hat aber eine Voraussetzung: Der IdP muss bereit sein, Ihnen ein Identity-Token auszustellen, und dafür brauchen Sie in der Regel ein Konto, ein Zahlungsmittel, eine Organisation oder eine andere institutionelle Verankerung.

Konkret:

- **Anonyme OSS-Mitwirkende** können ihren Code mit GPG signieren, und nachgelagerte Nutzer können ihren Fingerprint pinnen, ohne dass irgendjemand eine Person oder ein Unternehmen sein muss.
- Dieselben Mitwirkenden können Sigstore wahrscheinlich nicht auf dieselbe Weise nutzen, weil ihnen eine GitHub-Organisation oder eine vergleichbare institutionelle Verankerung fehlt, an die sich ihre Signaturidentität binden ließe.

Das ist auch eine bedeutsame *rechtliche* Eigenschaft. Der Fingerprint ist in vielen Rechtsordnungen ein *zulässiges Beweismittel* dafür, dass ein bestimmtes Dokument oder Artefakt vom Inhaber des zugehörigen privaten Schlüssels signiert wurde. Die Vertrauenskette ist direkt statt vermittelt, was manche Rechtssysteme als stärkeren Urheberschaftsnachweis werten als eine institutionelle Attestierung, die davon abhängt, dass ein Dritter vertrauenswürdig und rechenschaftspflichtig bleibt. (Abhängig von der Rechtsordnung; dies ist keine Rechtsberatung.)

Das heißt nicht pauschal „GPG > Sigstore“ – die institutionelle Verankerung von Sigstore ist in kommerziellen Kontexten ein Vorzug. Es ist vielmehr ein Grund, vor der Wahl darüber nachzudenken, *welche Art von Vertrauen Sie tatsächlich brauchen*, und zu erkennen, dass die beiden Paradigmen für unterschiedliche Szenarien optimiert sind.

## Abgrenzung der Anwendungsfälle

**GPG ist die richtige Wahl, wenn:**

- Das Artefakt von einem Paketmanager auf Betriebssystemebene (`dnf`, `yum`, `apt`, `zypper`, `pacman`) verarbeitet wird. Diese bringen eine native OpenPGP-Verifikation mit und verweigern standardmäßig die Installation unsignierter RPMs / DEBs.
- Das Ökosystem konservativ ist – RHEL, CentOS, Rocky, Debian, Ubuntu LTS, SUSE, Alpine, Embedded-Linux-Distributionen.
- Die Nutzer Sysadmins sind, die Legacy-Infrastruktur betreiben, auf der keine Werkzeuge zur Sigstore-Verifikation verfügbar sind.
- Der Signierende keine Firmen- bzw. Organisationsidentität hat (oder keine haben will).

**Sigstore ist die richtige Wahl, wenn:**

- Das Artefakt ein Container-Image, eine Kubernetes-Ressource oder eine Attestierung zur Software-Lieferkette (SLSA / in-toto) ist.
- Die Nutzer Kubernetes-Admission-Controller oder CI/CD-Systeme einsetzen, die die Sigstore-Verifikation bereits integrieren (`cosign verify`, `kyverno`, Policy Controller usw.).
- Das Team überprüfbare öffentliche Audit-Trails darüber will, wer was wann signiert hat – ohne sich auf die Disziplin eines langfristigen Schlüsselmanagements zu verpflichten.
- Das Team eine institutionelle Identität (eine GitHub-Organisation oder Ähnliches) hat, in der sich die Signaturidentität verankern lässt.

**Keines von beiden allein ist die richtige Wahl, wenn:** das Artefakt sowohl in alten (Betriebssystemebene) als auch in neuen (Cloud-native) Ökosystemen nutzbar sein muss. Siehe „Doppelsignatur“ weiter unten.

## Strategie der Doppelsignatur

**Doppelsignatur** (mitunter auch Dual-Signing genannt) bedeutet, für dasselbe Artefakt zwei unabhängige Signaturen zu erzeugen: eine je Paradigma. Jeder Nutzer verifiziert die Signatur, die zu seiner Toolchain passt; die Nutzer im anderen Ökosystem verifizieren die ihre; niemand muss seine Werkzeuge umstellen, um das Artefakt akzeptieren zu können.

Für ein RPM sieht eine typische Pipeline so aus:

1. Das `.rpm` bauen (unsigniert).
2. **GPG-Schicht.** `rpmsign --addsign package.rpm` – bettet einen OpenPGP-Signatur-Header in die RPM-Metadaten ein.
3. **Sigstore-Schicht.** `cosign sign-blob package.rpm` – erzeugt eine Detached Signature (`sig`) und ein Zertifikat (`cert`) mit Verweis auf einen Rekor-Logeintrag.
5. Das Artefakt, `sig` + `cert` + Bundle von cosign sowie den öffentlichen GPG-Schlüssel veröffentlichen.

### Wann sich die Doppelsignatur lohnt

Die Doppelsignatur ist den zusätzlichen CI- und Speicheraufwand wert, wenn:

- Das Artefakt in **beiden** Ökosystemen genutzt wird (Paketmanager auf Betriebssystemebene *und* Cloud-native Supply-Chain-Werkzeuge).
- Das Team den betrieblichen Mehraufwand tragen kann: zweimal in der CI signieren, zwei Artefaktsätze veröffentlichen, zwei Verifikationswege dokumentieren.
- Das Bedrohungsmodell des Teams sowohl alte als auch neue Angriffsflächen umfasst.

Konkrete Teams bzw. Projekte, bei denen das funktioniert hat: Kubernetes Upstream (signiert Container-Images mit cosign und zusätzlich Quellcode-Tarballs mit GPG); mehrere Linux-Distributionen, die neben ihren Betriebssystempaketen Cloud-native Artefakte ausliefern; das Sigstore-Projekt selbst.

### Wann die Doppelsignatur zu viel des Guten ist

Die Doppelsignatur ist den Aufwand **nicht** wert, wenn:

- Die Zielgruppe ausschließlich aus einem Ökosystem stammt.
- Das Artefakt nicht kontextübergreifend wiederverwendet wird.
- Sich das Team die doppelte CI-Komplexität nicht leisten kann.

### Hinweise zur hybriden Pipeline

Wird die Doppelsignatur eingeführt, sind einige praktische Punkte zu beachten:

- **Die Reihenfolge zählt.** Zuerst mit GPG signieren (ändert den RPM-Header), dann das resultierende RPM mit cosign signieren. In umgekehrter Reihenfolge würde cosign den Stand vor der GPG-Signatur signieren, und die GPG-Signatur wäre nicht durch Rekor abgedeckt.
- **Abdeckung durch das Transparenzlog.** Rekor verzeichnet den Artefakt-Hash mit dem Stand zum Zeitpunkt des Signierens. Die cosign-Signatur deckt das RPM nach der GPG-Signierung ab.
- **Kosten der Schlüsselrotation.** Die GPG-Schicht braucht weiterhin ein Konzept zur Schlüsselrotation; die Sigstore-Schicht rotiert von selbst (die Zertifikate sind kurzlebig). Beide Schichten haben voneinander unabhängige Betriebszyklen.
- **Dokumentation.** Das Team muss die Dokumentation für zwei Verifikationswege pflegen. README bzw. Doku brauchen Anleitungen sowohl für `rpm -K` als auch für `cosign verify-blob`.

## Verbreitung von Sigstore (2026)

Sigstore hat 2023 in der CNCF den Status „Graduated“ erreicht und wird heute produktiv eingesetzt von:

- **Kubernetes** Upstream – signierte Release-Artefakte und Container-Images.
- **GitHub** – die `gh` CLI kann Releases mit Cosign signieren.
- **npm** – Sigstore-basierte Attestierungen für npm-Pakete.
- **Mehreren Linux-Distributionen** – neben ihrer GPG-Signierung für Pakete auf Betriebssystemebene.
- **Dem Sigstore-Projekt selbst** – signiert seine eigenen Binaries sowohl mit GPG als auch mit Cosign.

## Grenzen von Sigstore

Einige Punkte sollten Sie im Blick behalten:

- **Zuverlässigkeit des OIDC IdP.** Die Vertrauenskette von Sigstore endet beim OIDC-Identitätsanbieter. Wird Ihre GitHub-Organisation kompromittiert, kann ein Angreifer Signaturzertifikate in Ihrem Namen erzeugen. Abwehren lässt sich das durch Härtung der OIDC-Identität (Organisationssicherheit, Branch Protection, verpflichtende 2FA usw.).
- **Wachstum von Rekor.** Der Merkle-Baum von Rekor ist append-only und wächst unbegrenzt. Full Nodes von Rekor halten den gesamten Baum vor; schlanke Clients können Inclusion Proofs gegen einen veröffentlichten Checkpoint verifizieren.
- **Zeitlich begrenzte Verifikationsfenster.** Die Zertifikate von Fulcio laufen nach ~10 Minuten ab. Im Moment des Signierens belegen sich Signaturen selbst, für die fortdauernde Gültigkeit muss jedoch das Transparenzlog geprüft werden.
- **(Noch) keine Unterstützung durch Paketmanager auf Betriebssystemebene.** Stand 2026 verifizieren `dnf`, `apt` usw. Cosign-Signaturen nicht nativ. Für die Verteilung auf Betriebssystemebene führt der Weg weiterhin über GPG.
- **Keine vorinstitutionelle Identität.** Sigstore braucht eine institutionelle Verankerung. Anonyme OSS-Mitwirkende ohne eine solche können mit Sigstore nicht so signieren, wie sie es mit GPG tun würden.

## Weiterführende Lektüre

- [0. Überblick über x-cmd/gpg](./0-x-cmd-gpg-overview.en.md) – was dieses Repo ist und wie die Wartungsrichtlinie aussieht.
- [1. Was ist GPG und wie verwende ich es?](./1-what-is-gpg-and-how-do-i-use-it.en.md) – Einführung für Endanwender; der Fingerprint als Vertrauensanker.
- [3. Strategie für Jahresschlüssel](./3-annual-key-strategy-explained.en.md) – Abwägungen bei der langfristigen Rotation von GPG-Schlüsseln; ergänzt die Sigstore-Schicht, falls Sie die Doppelsignatur einführen.
- [4. Namenskonventionen für GPG-UIDs](./4-gpg-uid-naming-conventions.en.md) – ™/® in UIDs; der Markenschutz gehört an anderer Stelle erledigt.
- [`CONTRIBUTING.md`](../CONTRIBUTING.md) – Konventionen für die Release-Pipeline, sobald eine Signaturstrategie gewählt ist.

## Quellen

- [Homepage des Sigstore-Projekts](https://www.sigstore.dev/)
- [Dokumentation zu Cosign](https://docs.sigstore.dev/policy-controller/overview)
- [Fulcio – die CA von Sigstore](https://github.com/sigstore/Fulcio)
- [Rekor – das Transparenzlog von Sigstore](https://github.com/sigstore/Rekor)
- [RFC 4880 – OpenPGP Message Format](https://datatracker.ietf.org/doc/html/rfc4880)
