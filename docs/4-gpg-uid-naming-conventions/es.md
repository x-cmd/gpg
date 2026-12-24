---
x-title: "Convenciones de nomenclatura para los UID de GPG"
x-desc: "Un análisis de la decisión de diseño sobre si incluir símbolos de marca registrada (™/®) en los User ID de las claves GPG: cuatro dimensiones (seguridad criptográfica, defensa legal, codificación en terminal, cultura de la comunidad de código abierto), tabla comparativa de cuatro convenciones y una opción recomendada por defecto."
x-sidebar: "Convenciones de nomenclatura para los UID de GPG"
x-keywords: "gpg, uid, user id, marca registrada, tm, ®, firma de paquetes, cultura de código abierto, codificación en terminal, antiphishing, defensa de marca, nomenclatura"
x-json-ld:
  '@context': https://schema.org
  '@graph':
    - '@type': TechArticle
      headline: "Convenciones de nomenclatura para los UID de GPG"
      inLanguage: 'es'
      about: "Si incluir símbolos de marca registrada en los User ID de las claves GPG"
---

# Convenciones de nombres para UID de GPG

Una decisión de diseño a la que los equipos acaban enfrentándose al publicar una clave GPG de firma de paquetes: si incluir un símbolo de marca (`™` o `®`) en el User ID (UID) de la clave. El UID es la etiqueta legible que aparece cuando los consumidores ejecutan `gpg --list-keys` o en cualquier interfaz que muestre los metadatos de la clave. *No* forma parte del material criptográfico (la huella digital y los bits de la clave no cambian en ningún caso), pero sí afecta al reconocimiento de marca, a la visualización en terminales y (en situaciones de ataque) a la claridad legal frente a la suplantación.

Aquí se recorren cuatro dimensiones que los equipos suelen sopesar al elegir una convención de UID: seguridad criptográfica, defensa legal, compatibilidad de codificación en terminales y recepción por la cultura de la comunidad de código abierto. Termina con una tabla comparativa y una opción recomendada por defecto.

## ¿Qué es exactamente un UID?

El UID de una clave GPG es la etiqueta `Name (comment) <email>` almacenada en el paquete user-id de la clave. El titular de la clave puede editarlo y no participa en ninguna operación criptográfica: la verificación usa la huella digital, no el texto del UID. Los UID son metadatos de presentación.

Las convenciones habituales de UID tienen este aspecto:

```
Acme Corporation (Official Package Signing Key) <packages@acme.example>
```

La primera parte (`Acme Corporation`) es la marca. La parte entre paréntesis (`Official Package Signing Key`) es la etiqueta de propósito. La parte entre corchetes angulares (`<packages@acme.example>`) es el correo de contacto, aunque en las claves de firma de paquetes suele ser una cuenta de rol, no una personal.

## Dimensión 1: seguridad criptográfica

**Añadir el símbolo no cambia nada en cuanto a seguridad.**

`dnf` / `rpm` / `gpg --verify` validan las firmas contra la relación matemática entre la clave pública y la privada, no contra la cadena del UID. Tanto si el UID dice `Acme`, `Acme®`, `Acme™` o `Acme (TM)`, los bytes que se firman y verifican son los mismos. El símbolo es un metadato; no influye en la validez de la firma, en la huella digital de la clave ni en el establecimiento de la confianza.

La defensa real contra la sustitución maliciosa es la combinación de:

- clave privada fuera de infraestructura accesible públicamente
- clave pública entregada por HTTPS desde un dominio que controla el equipo
- huella digital fijada por los consumidores contra una referencia independiente

El texto del UID es irrelevante para todo ello.

## Dimensión 2: defensa legal / anti-phishing

El argumento legal a favor de añadir `™`/`®` es más o menos este: si demandan a un impostor por infracción de marca, la presencia de la marca en las claves *propias* del equipo dificulta que el impostor alegue "no sabíamos que era una marca" o "solo usamos la palabra sin más". El argumento tiene peso en algunas jurisdicciones y es débil en otras.

**A favor (con el símbolo):**

- Un impostor que copie el `Acme` *sin símbolo* puede alegar de forma verosímil que "es un término técnico genérico, no una marca". Añadir `™` o `®` hace evidente la reivindicación de marca y reduce el margen de argumentación del impostor.
- Si el impostor copia también la forma *con símbolo* (`Acme™`), es una prueba clara de suplantación intencionada, y la marca explícita puede ayudar a los tribunales a apreciar una infracción dolosa, lo que puede aumentar la indemnización.

**En contra (sin el símbolo):**

- La protección de una marca suele descansar en el certificado de registro, no en si el símbolo aparece en los metadatos de GPG. La mayoría de las jurisdicciones no exigen que el carácter `™`/`®` esté presente en cada artefacto público para hacer valer la marca.
- El argumento legal presupone un litigio en curso; en el 99 % de los casos, en los que no se presenta ninguna demanda, el símbolo no ofrece ninguna protección práctica.

**Veredicto:** el símbolo ayuda *marginalmente* en escenarios legales de confrontación; en cualquier caso, la protección descansa en el registro de la marca y en el canal oficial de distribución. No confíes en el texto del UID como defensa principal contra el phishing.

## Dimensión 3: codificación y visualización en terminales

**`®` es arriesgado; `™` suele funcionar bien; el texto plano es universal.**

`®` (U+00AE) y `™` (U+2122) son Unicode válido, pero su comportamiento en terminales mínimos o sin UTF-8 varía:

- En una configuración regional UTF-8 moderna (`LANG=en_US.UTF-8` o similar), ambos se muestran correctamente en cualquier terminal decente.
- En entornos mínimos o heredados (configuraciones antiguas de PuTTY / SecureCRT, ciertas distribuciones embebidas, imágenes base de alpine o logs de CI que eliminan UTF-8), `®` tiene muchas más probabilidades que `™` de mostrarse como un glifo de sustitución (`Acme?`, `Acme\xAE`, etc.). Esto se debe a que `®` está en el bloque Latin-1 supplement (0x00A0–0x00FF) y algunas páginas de códigos heredadas tratan los bytes 0xA0–0xFF como caracteres de control; `™` está en un bloque exclusivo de Unicode y tiende a mostrarse de forma coherente siempre que la configuración regional sea Unicode.
- `(TM)` (los caracteres ASCII literales) se muestra de forma idéntica en todas partes: es texto plano.

Una visualización corrupta no rompe la verificación (`gpg --verify` trabaja con bytes, no con glifos), pero perjudica de forma apreciable el *aspecto profesional* del UID cuando un usuario lista la clave en un terminal mal configurado, justo en el momento en que se está formando la impresión de la marca.

**Veredicto:** si se usa algún símbolo, `(TM)` (ASCII plano) es el más seguro. `®` e incluso `™` son técnicamente correctos en sistemas modernos, pero conllevan un riesgo real de verse rotos en la larga cola de entornos heredados o mínimos.

## Dimensión 4: cultura de la comunidad de código abierto

Esta dimensión es real, aunque sea más difusa que las demás.

En la infraestructura de código abierto, los UID de claves GPG suelen leerse como *etiquetas de identidad*, no como *superficies de marketing*. El patrón histórico, observable en Red Hat, SUSE, Canonical, Debian y similares, son UID limpios y descriptivos sin adornos `™`/`®`. Por ejemplo:

- Red Hat: `Red Hat, Inc. (release key 2) <security@redhat.com>`
- SUSE: `SUSE Linux Enterprise Server 12 ...`
- Canonical (Ubuntu): `Ubuntu Archive Automatic Signing Key <ftpmaster@ubuntu.com>`

Estas organizaciones tienen marcas registradas válidas, pero mantienen sus UID de GPG puramente descriptivos. La defensa de la marca la hacen en el aviso de marcas al pie de la página web y en el dominio oficial, no en los metadatos de GPG.

Por qué importa en la práctica: cuando un usuario ejecuta `sudo rpm --import` y en el terminal aparece una clave con un `®` o un `™` llamativo, la impresión *es* distinta de la que produce una etiqueta limpia. A algunos usuarios (sobre todo la larga cola de operadores que trabajan en entornos de baja confianza y están acostumbrados a desconfiar de cualquier cosa que parezca autopromoción agresiva) la forma cargada de símbolos les genera rechazo. No es un efecto importante, pero es real.

## Comparación de las cuatro convenciones

| Convención                              | Ejemplo de UID                                             | Compat. | Legal | Comunidad | Veredicto |
| ---                                     | ---                                                        | ---    | ---   | ---       | ---   |
| **1. Con símbolo (`®`)**                | `Acme® (Official Package Signing Key) <…>`                 | ⚠️    | ✓✓    | –         | Evitar: el riesgo de codificación supera la ventaja legal |
| **2. Con símbolo (`™`)**                | `Acme™ (Official Package Signing Key) <…>`                 | ⚠️    | ✓✓    | –         | Aceptable pero innecesaria |
| **3. `(TM)` en texto plano**            | `Acme (TM) (Official Package Signing Key) <…>`             | ✓✓    | ✓     | ≈         | Aceptable si la ventaja legal es un requisito estricto |
| **4. Texto plano (opción recomendada por defecto)** | `Acme (Official Package Signing Key) <packages@acme.example>` | ✓✓    | ≈     | ✓✓        | Recomendada |

Notas sobre las columnas:

- **Compat.** = fiabilidad de la visualización en terminales mínimos o sin UTF-8. `✓✓` = funciona en todas partes; `⚠️` = riesgo real en la larga cola de entornos heredados o mínimos.
- **Legal** = valor marginal como prueba anti-phishing en un posible litigio. `≈` no significa cero (la protección de la marca descansa en el registro y el canal oficial); significa que el texto del UID no aporta por sí solo un valor legal relevante.
- **Comunidad** = recepción subjetiva de la comunidad de código abierto a primera vista.

## Opción recomendada por defecto

Adopta la convención 4: un UID limpio y descriptivo, sin símbolo:

```
Acme (Official Package Signing Key) <packages@acme.example>
```

Lleva la defensa de la marca a los lugares adecuados:

- **`TRADEMARK.md`** en el repositorio del proyecto (y en el sitio del equipo): un aviso explícito "Acme is a trademark of …" con referencia al certificado de registro. Es el lugar estándar donde la comunidad de código abierto espera encontrar los avisos de marcas.
- **Pie del sitio del equipo**: el mismo aviso, visible en todas las páginas donde se haga referencia a la clave.
- **Fijación de la huella digital**: enseña a los consumidores a verificar la huella digital contra una referencia independiente, no a reconocer el UID. El UID es una etiqueta; la huella digital es el ancla de confianza.

Esta combinación coincide con lo que hacen Red Hat, SUSE, Canonical y Debian, y sitúa la defensa de la marca donde realmente tiene efecto legal y operativo.

## Cuándo apartarse de ella

Los equipos con un problema de marca adversarial *concreto* (un competidor identificado que publica claves parecidas, campañas de phishing activas contra la marca del equipo) pueden razonablemente elegir la convención 3 (`(TM)` en texto plano). El riesgo de codificación es nulo y la claridad legal marginal es real, aunque pequeña. Las convenciones 1 y 2 son difíciles de recomendar: el riesgo de codificación es real y la ventaja legal no es lo bastante grande para compensarlo.

## Dónde seguir leyendo

- [1. ¿Qué es GPG y cómo se usa?](./1-what-is-gpg-and-how-do-i-use-it.en.md): la perspectiva del usuario final; la huella digital como ancla de confianza.
- [3. Estrategia de claves anuales](./3-annual-key-strategy-explained.en.md): ventajas e inconvenientes de la rotación de claves a largo plazo.
- [`CONTRIBUTING.md`](../CONTRIBUTING.md): cómo se publica una clave una vez elegida la convención de UID.
