---
x-title: "Sigstore, Cosign y la doble firma"
x-desc: "Un único artículo completo sobre Sigstore: qué es Sigstore, qué es Cosign y cómo encajan Fulcio y Rekor; escenarios de usuario final para verificar artefactos firmados con Sigstore; comparación con GPG; la distinción de la confianza preinstitucional; la estrategia de doble firma y cuándo merece la pena. **Independiente de cualquier proyecto; exploratorio.**"
x-sidebar: "Sigstore, Cosign y la doble firma"
x-keywords: "sigstore, cosign, fulcio, rekor, registro de transparencia, firma sin claves, oci, contenedor, slsa, cadena de suministro, gpg frente a sigstore, doble firma, firma dual, cncf, cosign verify, usuario final"
x-json-ld:
  '@context': https://schema.org
  '@graph':
    - '@type': TechArticle
      headline: "Sigstore, Cosign y la doble firma"
      inLanguage: 'es'
      about: "El ecosistema Sigstore / Cosign, comparación con GPG y doble firma"
---

# Sigstore, Cosign y la doble firma

En 2026, dos paradigmas de firma distintos dominan la seguridad de la cadena de suministro de software. **GPG** es el estándar de facto para firmar software desde los años noventa; **Sigstore** es un ecosistema más reciente (2021+) centrado en la firma *keyless* (sin claves), respaldada por un proveedor de identidad OIDC y un registro de transparencia público. Este es el artículo unificado sobre Sigstore: recorrido por el ecosistema (Cosign / Fulcio / Rekor), escenarios de verificación para el usuario final, comparación con GPG, la distinción de la confianza preinstitucional y la estrategia de doble firma.

> **Estado: exploratorio.** En el momento de escribir esto, el equipo de x-cmd no ha adoptado ninguno de los dos enfoques para firmar releases reales.

## Escenarios de usuario final: verificar artefactos firmados con Sigstore

Si eres un usuario final que verifica un artefacto firmado con Sigstore (una imagen de contenedor OCI, un blob acompañado de la salida de `cosign sign-blob`, etc.), el flujo habitual es:

### Escenario A: verificar una imagen de contenedor

```sh
# Install cosign (https://docs.sigstore.dev/cosign/installation/)
# Then:
cosign verify --keyless \
  ghcr.io/example/app:v1.2.3 \
  --certificate-identity-regexp '^https://github.com/example/.*$' \
  --certificate-oidc-issuer 'https://token.actions.githubusercontent.com'
```

Esto comprueba que:

1. La firma se generó con un certificado emitido por Fulcio con el emisor OIDC esperado (en este caso, GitHub Actions).
2. La identidad del certificado coincide con el patrón esperado (en este caso, cualquier cosa bajo `github.com/example/`).
3. La firma está registrada en Rekor con una prueba de inclusión válida.
4. El digest de la imagen coincide con el digest firmado.

La salida esperada termina con `Verified OK`. Cualquier otra cosa (`FAILED to verify`, una identidad OIDC inesperada) significa que debes parar e investigar.

### Escenario B: verificar un blob con sig + cert + bundle separados

Para artefactos que no son imágenes de contenedor (un RPM, un tarball de release, un binario), quien publica suele distribuir la firma como tres archivos independientes junto al artefacto:

```text
package.rpm        ← the artifact
package.rpm.sig    ← the signature (binary or base64)
package.rpm.cert   ← the Fulcio certificate
package.rpm.bundle ← the Rekor inclusion proof
```

Verificación:

```sh
cosign verify-blob \
  --signature package.rpm.sig \
  --certificate package.rpm.cert \
  --bundle package.rpm.bundle \
  --certificate-identity your-identity \
  --certificate-oidc-issuer https://your-idp/ \
  package.rpm
```

La salida esperada termina con `Verified OK`.

### Escenario C: contrastar la identidad OIDC

La identidad OIDC es lo más importante que hay que verificar: en Sigstore es el equivalente criptográfico de la «firma» de quien publica. Una identidad de firma en CI típica:

```text
https://github.com/example/app/.github/workflows/release.yml@refs/tags/v1.2.3
```

Quien publica te dice qué debes esperar; tú lo fijas literalmente en `cosign verify`. Si el campo de identidad del certificado no coincide, la firma la ha generado otra cosa, posiblemente un atacante que en ese momento tenía el control de la cuenta OIDC.

### Errores frecuentes (usuario final)

- **Regex de identidad OIDC incorrecta.** Un patrón demasiado laxo (`.*example.*`) acepta más de lo que pretendías. Fíjalo específicamente al workflow o repo en el que confías.
- **`--certificate-identity-regexp` obsoleto.** Si quien publica cambia la ruta del archivo del workflow, la regex dejará de coincidir. Actualízala con cada nueva release.
- **Falta el bundle.** Sin `--bundle`, cosign recurre a consultar el Rekor público, lo cual está bien para usuarios finales, pero es más lento. Quienes distribuyen artefactos para uso offline deberían incluir la prueba de inclusión en el bundle.
- **Confundir Cosign con Docker Content Trust.** Son ecosistemas distintos; `cosign verify` no comprueba las firmas de `DOCKER_CONTENT_TRUST`, y viceversa.

## Resumen en un párrafo

**Sigstore** es un proyecto (originado en Google y hoy proyecto graduado de la CNCF bajo la Linux Foundation) que ofrece firma de software *keyless*: certificados de corta duración vinculados a identidades OIDC, anotados en un registro público de solo anexado, con herramientas de verificación. **Cosign** es la herramienta CLI de Sigstore para firmar y verificar imágenes de contenedor, blobs, atestaciones y artefactos similares. **Fulcio** es la autoridad de certificación que emite los certificados de firma de corta duración. **Rekor** es el registro de transparencia que anota públicamente cada evento de firma. En conjunto, permiten a un equipo publicar artefactos firmados *sin gestionar ninguna clave privada de larga duración*; la contrapartida es que la identidad de firma queda anclada a un proveedor de identidad OIDC (normalmente GitHub o Google), no a una clave en poder del equipo.

## Las tres piezas

![cosign](https://repo.x-cmd.io/cosign.svg)

### Cosign: la CLI

Cosign es la herramienta de cara al usuario. Hace dos cosas: **firmar** (generar una firma, un certificado y una entrada en el registro de transparencia) y **verificar** (comprobar que una firma la ha generado una identidad concreta y que está registrada en Rekor).

Comandos habituales:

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

`--keyless` es la opción predeterminada en 2026: la gracia de Sigstore es precisamente que no necesitas una clave privada de larga duración.

### Fulcio: la autoridad de certificación

Fulcio es la CA que emite los certificados de firma de corta duración. Cuando ejecutas `cosign sign --keyless`:

1. Cosign pide a tu proveedor de identidad OIDC (normalmente GitHub Actions o `gh auth login`) un token de identidad OIDC: un JWT firmado que afirma «soy el usuario X de la organización Y».
2. Cosign envía ese token a Fulcio.
3. Fulcio verifica el token OIDC y emite un certificado de firma X.509 que vincula la identidad OIDC (p. ej., `https://github.com/example/.github/workflows/release.yml@refs/tags/v1.2.3`) a una clave pública nueva generada para este evento de firma.
4. El certificado caduca a los ~10 minutos (Fulcio está configurado por defecto con certificados de vida corta).
5. Cosign usa la clave privada correspondiente para firmar el artefacto y después la desecha.

A continuación, el artefacto firmado, la firma y el certificado se envían a Rekor para su anotación en el registro de transparencia.

### Rekor: el registro de transparencia

Rekor es un árbol de Merkle de solo anexado y enlazado mediante hashes que contiene todos los eventos de firma que ha procesado la red de Sigstore. En cada evento de firma, Cosign agrupa la firma, el certificado y el hash del artefacto y los envía como una entrada de Rekor; Rekor devuelve una prueba de inclusión que liga la entrada a la raíz de Merkle.

Consecuencias prácticas:

- Cada evento de firma es **público** y **a prueba de manipulaciones encubiertas**.
- Rekor crece indefinidamente; los nodos completos almacenan el árbol entero.
- Rekor lo opera el proyecto Sigstore; los clientes se comunican con una instancia pública en `rekor.sigstore.dev`, pero también pueden ejecutar la suya propia.

### Herramientas de apoyo

Otras cuantas herramientas completan el ecosistema:

- **gitsign**: firma commits de Git con Sigstore (Cosign + Fulcio + Rekor) en lugar de GPG. Un sustituto directo de `git commit -S`.
- **Integración con policy-controller / kyverno**: webhooks de admisión de Kubernetes que rechazan toda imagen firmada con Cosign cuya firma no se verifique frente a la identidad configurada.
- **Procedencia SLSA**: las herramientas de Sigstore suelen firmar y verificar atestaciones de procedencia SLSA (in-toto) junto con las firmas de artefactos.
- **Integración con The Update Framework (TUF)**: los metadatos firmados con TUF se pueden firmar con Cosign.

## Flujo típico de firma y verificación

### Firma (lado de quien publica)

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

### Verificación (lado del consumidor)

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

Cada paso se puede comprobar de forma independiente.

## Sigstore frente a GPG

| Dimensión                 | GPG (tradicional)                                              | Sigstore (keyless)                                                  |
| ---                       | ---                                                            | ---                                                                  |
| **Mecanismo central**        | Firmas con una clave privada de larga duración; se verifica con la clave pública correspondiente. | Firmas con un certificado de corta duración (~10 min) vinculado a una identidad OIDC; se verifica mediante la cadena de certificados y la entrada del registro de transparencia. |
| **Carga de gestión de credenciales**     | Una clave privada de larga duración que hay que generar, distribuir, rotar y proteger. Filtración = riesgo de falsificación histórica durante toda la vida de la clave. | No hay clave de larga duración. En cada evento de firma se genera un par de claves nuevo dentro del propio proceso de firma; la parte privada se destruye inmediatamente después. |
| **Raíz de confianza**            | La clave pública, entregada por un canal de confianza (HTTPS desde un dominio controlado por el equipo), más lo que el consumidor importe en su keyring. | El proveedor de identidad OIDC (GitHub, Google, etc.) que avala la identidad de firma, más el registro de transparencia de Sigstore (Rekor), que anota públicamente cada evento de firma. |
| **Auditoría / no repudio** | Débil: una firma dice «esta clave firmó este artefacto», pero no te indica dónde ni cuándo de ninguna forma pública y verificable. | Fuerte: cada firma se replica en Rekor con la identidad OIDC, el hash del artefacto y una marca de tiempo. Cualquiera puede auditar quién firmó qué, cuándo y desde qué identidad. |
| **Encaje en el ecosistema**         | Nativo en RPM / DEB / Apt / Pacman. La verificación está integrada en los gestores de paquetes del sistema operativo. | Nativo en imágenes de contenedor OCI, controladores de admisión de Kubernetes, paquetes npm y atestaciones de GitHub Actions. Soporte limitado en los gestores de paquetes del sistema operativo a fecha de 2026. |
| **Revocación**            | Posible mediante el certificado de revocación de OpenPGP, pero distribuir la propia revocación es un problema que hay que resolver a mano. | Implícita: los certificados son de corta duración por diseño; la revocación es automática (sin certificado nuevo = sin firma nueva). |
| **Sustrato de confianza**      | Entre pares: cualquiera puede firmar y cualquiera puede fijar una clave; funciona para individuos y proyectos preinstitucionales. | Institucional: anclado a un proveedor de identidad OIDC (GitHub, Google, …); exige ser una entidad conocida. |

### Análisis de la raíz de confianza

**La cadena de confianza de GPG** recorre tres capas:

1. Las matemáticas: la validez de la firma (siempre se cumple si el par de claves no ha sido manipulado).
2. La clave: los *bytes concretos* de la clave pública que importa el consumidor. La huella digital es un compromiso de 160 bits; si tienes los bytes correctos, quedas criptográficamente ligado a quien los generó.
3. El canal: cómo obtuvo el consumidor esos bytes. La confianza real reside aquí: `https://x-cmd.com/gpg/`, tarballs de release firmados, un curl desde un USB verificado. Defensa: confiar en el canal
+ fijar la huella digital.

**La cadena de confianza de Sigstore** recorre:

1. Las matemáticas: la validez de la firma frente al certificado de corta duración.
2. El certificado: un certificado x.509 emitido por Fulcio que vincula una identidad OIDC a una clave pública generada para este único evento de firma.
3. La entrada del registro: un asiento de Rekor que compromete el certificado, el hash del artefacto y la identidad OIDC en un árbol de Merkle cuya raíz se publica periódicamente.

### Confianza subjetiva: GPG como mecanismo preinstitucional

El diseño de GPG tiene una propiedad que es fácil pasar por alto en las comparaciones técnicas: es un mecanismo de confianza *preinstitucional*. Dos partes pueden establecer una prueba criptográfica de identidad y acuerdo, admisible ante un tribunal, antes de que ninguna de ellas sea una persona, una entidad jurídica o una organización constituida.

Esto funciona porque la cadena de confianza de GPG es *entre pares*: eliges confiar en una clave concreta porque así lo has decidido, no porque una institución la haya avalado. La cadena termina en tu propio juicio (confianza subjetiva) y, una vez registrado ese juicio (p. ej., al importar la clave en tu keyring), las matemáticas toman el relevo.

El diseño de Sigstore, en cambio, termina en un *IdP OIDC*, normalmente GitHub, Google o Microsoft. Son actores institucionales con personalidad jurídica. Una identidad de firma en Sigstore es *alguien a quien el IdP ha aceptado avalar*. Eso resulta útil en la mayoría de los contextos comerciales, pero tiene un requisito previo: el IdP tiene que estar dispuesto a emitirte un token de identidad, lo que normalmente exige que tengas una cuenta, un método de pago, una organización o algún otro anclaje institucional.

En concreto:

- Los **colaboradores anónimos de OSS** pueden firmar su código con GPG, y los consumidores posteriores pueden fijar su huella digital, sin que nadie tenga que ser una persona o una empresa.
- Ese mismo colaborador probablemente no pueda usar Sigstore de la misma forma, porque no tiene una organización de GitHub ni un anclaje institucional equivalente al que vincular su identidad de firma.

Es, además, una propiedad *jurídica* relevante. En muchas jurisdicciones, la huella digital es una *prueba admisible* de que un documento o artefacto concreto fue firmado por el titular de la clave privada correspondiente. La cadena de confianza es directa y no mediada, algo que algunos marcos jurídicos consideran una prueba de autoría más sólida que una atestación institucional que depende de que un tercero siga siendo fiable y responsable. (Depende de la jurisdicción; esto no es asesoramiento jurídico.)

Esto no significa que «GPG > Sigstore» en general: el anclaje institucional de Sigstore es una ventaja en contextos comerciales. Es un motivo para pensar *qué tipo de confianza necesitas realmente* antes de elegir uno, y para reconocer que los dos paradigmas están optimizados para escenarios distintos.

## Límites de los casos de uso

**GPG es la opción adecuada cuando:**

- El artefacto lo consume un gestor de paquetes del sistema operativo (`dnf`, `yum`, `apt`, `zypper`, `pacman`). Estos llevan integrada la verificación OpenPGP nativa y por defecto se niegan a instalar RPM / DEB sin firmar.
- El ecosistema es conservador: RHEL, CentOS, Rocky, Debian, Ubuntu LTS, SUSE, Alpine, distros Linux embebidas.
- Los consumidores son administradores de sistemas que mantienen infraestructura heredada donde no hay herramientas de verificación de Sigstore.
- Quien firma no tiene (o no quiere tener) una identidad corporativa o de organización.

**Sigstore es la opción adecuada cuando:**

- El artefacto es una imagen de contenedor, un recurso de Kubernetes o una atestación de la cadena de suministro de software (SLSA / in-toto).
- El consumidor tiene controladores de admisión de Kubernetes o sistemas de CI/CD que ya integran la verificación de Sigstore (`cosign verify`, `kyverno`, policy controllers, etc.).
- El equipo quiere pistas de auditoría públicas y verificables de quién firmó qué y cuándo, sin comprometerse a la disciplina que exige gestionar claves a largo plazo.
- El equipo tiene una identidad institucional (una organización de GitHub o similar) a la que anclar la identidad de firma.

**Ninguno de los dos basta por sí solo cuando:** el artefacto tiene que poder consumirse tanto en ecosistemas antiguos (de sistema operativo) como nuevos (cloud-native). Consulta «Estrategia de doble firma» más abajo.

## Estrategia de doble firma

La **doble firma** (a veces llamada firma dual) consiste en generar dos firmas independientes sobre el mismo artefacto: una en cada paradigma. Cada consumidor verifica la firma que corresponde a sus herramientas; los del otro ecosistema verifican la suya; nadie tiene que cambiar de herramientas para aceptar el artefacto.

Para un RPM, un pipeline típico:

1. Compila el `.rpm` (sin firmar).
2. **Capa GPG.** `rpmsign --addsign package.rpm`: incrusta una cabecera de firma OpenPGP en los metadatos del RPM.
3. **Capa Sigstore.** `cosign sign-blob package.rpm`: genera una firma separada (`sig`) y un certificado (`cert`) que hacen referencia a una entrada del registro Rekor.
5. Publica el artefacto, el `sig` + `cert` + bundle de cosign y la clave pública GPG.

### Cuándo merece la pena la doble firma

La doble firma justifica el coste adicional de CI y almacenamiento cuando:

- El artefacto lo consumen **ambos** ecosistemas (gestores de paquetes del sistema operativo *y* herramientas cloud-native de cadena de suministro).
- El equipo puede asumir la sobrecarga operativa: firmar dos veces en CI, publicar dos conjuntos de artefactos y documentar dos vías de verificación.
- El modelo de amenazas del equipo incluye superficies de ataque tanto antiguas como nuevas.

Ejemplos concretos de equipos y proyectos donde ha funcionado: Kubernetes upstream (firma las imágenes de contenedor con cosign y los tarballs de código fuente con GPG); varias distribuciones Linux que publican artefactos cloud-native junto a sus paquetes de sistema operativo; el propio proyecto Sigstore.

### Cuándo la doble firma es excesiva

La doble firma **no** compensa la sobrecarga cuando:

- El público pertenece exclusivamente a un ecosistema.
- El artefacto no se reutiliza en distintos contextos.
- El equipo no puede permitirse duplicar la complejidad de CI.

### Notas sobre el pipeline híbrido

Si se adopta la doble firma, conviene tener en cuenta algunas cuestiones prácticas:

- **El orden importa.** Firma primero con GPG (modifica la cabecera del RPM) y después firma con cosign el RPM resultante. Si inviertes el orden, cosign firmaría el estado previo a GPG y la firma GPG no quedaría cubierta por Rekor.
- **Cobertura del registro de transparencia.** Rekor anota el hash del artefacto tal como está en el momento de la firma. La firma de cosign cubre el RPM posterior a GPG.
- **Coste de la rotación de claves.** La capa GPG sigue necesitando un plan de rotación de claves; la capa Sigstore rota sola (los certificados son de corta duración). Las dos capas tienen ritmos operativos independientes.
- **Documentación.** El equipo tiene que mantener la documentación de dos vías de verificación. El README y los docs necesitan las recetas tanto de `rpm -K` como de `cosign verify-blob`.

## Adopción de Sigstore (2026)

Sigstore se graduó en la CNCF en 2023 y hoy lo usan en producción:

- **Kubernetes** upstream: artefactos de release e imágenes de contenedor firmados.
- **GitHub**: la CLI `gh` puede firmar releases con Cosign.
- **npm**: atestaciones basadas en sigstore para paquetes npm.
- **Varias distribuciones Linux**: junto con su firma GPG de los paquetes de sistema operativo.
- **El propio proyecto Sigstore**: firma sus binarios con GPG y con Cosign.

## Limitaciones de Sigstore

Algunas cosas que conviene tener presentes:

- **Fiabilidad del IdP OIDC.** La cadena de confianza de Sigstore termina en el proveedor de identidad OIDC. Si tu organización de GitHub se ve comprometida, un atacante puede obtener certificados de firma haciéndose pasar por ti. La defensa es blindar la identidad OIDC (seguridad de la organización, protección de ramas, 2FA obligatorio, etc.).
- **Crecimiento de Rekor.** El árbol de Merkle de Rekor es de solo anexado y crece indefinidamente. Los nodos completos de Rekor almacenan el árbol entero; los clientes ligeros pueden verificar pruebas de inclusión frente a un checkpoint publicado.
- **Ventanas de verificación limitadas en el tiempo.** Los certificados de Fulcio caducan en ~10 minutos. Las firmas se autoatestiguan en el momento de firmar, pero para que sigan siendo válidas hay que consultar el registro de transparencia.
- **Sin soporte en los gestores de paquetes del sistema operativo (todavía).** A fecha de 2026, `dnf`, `apt`, etc. no verifican de forma nativa las firmas de Cosign. Para la distribución a nivel de sistema operativo, GPG sigue siendo el camino.
- **Sin identidad preinstitucional.** Sigstore necesita un anclaje institucional. Un colaborador anónimo de OSS que no lo tenga no puede firmar con Sigstore igual que firmaría con GPG.

## Qué leer a continuación

- [0. Visión general de x-cmd/gpg](./0-x-cmd-gpg-overview.en.md): qué es este repo y la política de mantenimiento.
- [1. ¿Qué es GPG y cómo se usa?](./1-what-is-gpg-and-how-do-i-use-it.en.md): introducción para usuarios finales; la huella digital como ancla de confianza.
- [3. Estrategia de claves anuales](./3-annual-key-strategy-explained.en.md): ventajas e inconvenientes de la rotación de claves GPG a largo plazo; se complementa con la capa Sigstore si adoptas la doble firma.
- [4. Convenciones de nomenclatura de UID en GPG](./4-gpg-uid-naming-conventions.en.md): ™/® en los UID; la defensa de la marca se hace en otra parte.
- [`CONTRIBUTING.md`](../CONTRIBUTING.md): convenciones del pipeline de release una vez elegida una estrategia de firma.

## Fuentes

- [Página principal del proyecto Sigstore](https://www.sigstore.dev/)
- [Documentación de Cosign](https://docs.sigstore.dev/policy-controller/overview)
- [Fulcio: la CA de Sigstore](https://github.com/sigstore/Fulcio)
- [Rekor: el registro de transparencia de Sigstore](https://github.com/sigstore/Rekor)
- [RFC 4880: formato de mensajes OpenPGP](https://datatracker.ietf.org/doc/html/rfc4880)
