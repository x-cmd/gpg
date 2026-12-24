---
x-title: "Cómo protege x-cmd/gpg a nuestros usuarios, y cómo usarlo"
x-desc: "Cómo el keyring GPG del equipo de x-cmd protege a los usuarios finales frente a ataques a la cadena de suministro, y cómo usar esas claves en la práctica: instalar un paquete firmado, verificar una release y contrastar un fingerprint con una referencia independiente."
x-sidebar: "Cómo protege x-cmd/gpg a nuestros usuarios"
x-keywords: "gpg, qué es gpg, tutorial de gpg, clave pública, clave privada, clave gpg, firma gpg, gpg verify, gpg import, x gpg, usuario final, cadena de suministro, ancla de confianza"
x-json-ld:
  '@context': https://schema.org
  '@graph':
    - '@type': TechArticle
      headline: "Cómo protege x-cmd/gpg a nuestros usuarios, y cómo usarlo"
      inLanguage: 'es'
      about: "Cómo protege x-cmd/gpg a los usuarios finales y cómo usan estos el keyring"
---

# Cómo protege x-cmd/gpg a nuestros usuarios y cómo usarlo

Al publicar este repositorio de claves, el trabajo del equipo de x-cmd es garantizar que, cuando instales x-cmd en tu máquina, tengas una prueba criptográfica de que los bytes vinieron de nosotros y no de un impostor. Este artículo te explica *cómo te protegemos* (cuál es el modelo de confianza y cuáles son los compromisos del equipo) y *cómo se usa en la práctica* (instalar un paquete firmado, verificar una release y fijar una huella digital contra una referencia independiente).

El artículo presupone Linux/macOS con `gpg` (o `gpg2`) instalado. La mayoría de las distribuciones lo incluyen por defecto; si la tuya no, `dnf install gnupg2` / `apt install gnupg2`.

## Cómo te protegemos

El modelo de confianza es deliberadamente pequeño y explícito. Tres cosas juntas hacen que el sistema sea seguro:

1. **El repositorio es la fuente canónica.** Este repositorio es el único lugar donde el equipo mantiene el llavero. No operamos un servidor de claves aparte ni distribuimos a través de CDN. Cada byte de las claves públicas sale de este repositorio.
2. **Los consumidores descargan por HTTPS desde un dominio que controlamos.** `https://raw.githubusercontent.com/x-cmd/gpg/...` y `https://x-cmd.com/gpg/...` son los únicos dos canales que el equipo avala. Ambos apuntan a los mismos bytes: el primero es la fuente y el segundo es una capa de presentación que se genera a partir de este repositorio en el momento del despliegue.
3. **Los consumidores fijan la huella digital contra una referencia independiente.** Importar una clave no basta: los bytes podrían ser erróneos. La huella digital tiene que coincidir con una fuente *independiente* (tu propio conocimiento por un canal externo, una referencia de `index.tsv` o el sitio del equipo). La comparación a tres bandas (llavero local, `index.tsv` y sitio del equipo) es el paso que sostiene todo.

Así se traducen en la práctica los compromisos del equipo:

- **Solo el equipo puede modificar `keyring/` o `index.tsv`.** Las pull requests externas se cierran sin fusionar. Es un principio de cadena de suministro, no una cortesía: una PR que sustituye una huella digital real por otra parecida es un ataque, no una contribución.
- **La rotación de claves es responsabilidad del equipo.** Cuando una clave caduca o rota, el equipo publica la nueva en este repositorio y actualiza `index.tsv`. La clave antigua sigue disponible en `keyring/archive/` para que las verificaciones históricas sigan pasando.
- **Documentado en lenguaje claro, sin marketing.** La documentación explica qué hacemos y por qué. Si encuentras una laguna o algo que podamos mejorar, abre una issue: agradecemos los comentarios.

Lo que *no* hacemos:

- **No publicamos en keys.openpgpg.org ni en keyserver.ubuntu.com.** Las claves se distribuyen a través de este repositorio. Si encuentras nuestra clave en un servidor de claves público, la ha puesto allí alguien que no somos nosotros.
- **No autorizamos ningún mirror ni proxy CDN de terceros.** Descarga directamente desde `raw.githubusercontent.com` o `x-cmd.com`. Consulta el pie de la LICENSE para ver la cláusula sobre redistribución mediante proxy.
- **No tomamos postura sobre si debes conservar claves antiguas en tu host.** Es una decisión del usuario; consulta [5. Sigstore, Cosign y la doble firma](./5-sigstore-cosign-and-double-signing.en.md) para conocer la filosofía.

## Qué es GPG, en pocas palabras

**GPG** (GNU Privacy Guard) es un programa de cifrado de código abierto que implementa el estándar **OpenPGP**. Realiza las acciones criptográficas: cifrar, descifrar, generar firmas y verificar firmas. Es el programa.

Una **clave GPG** es la credencial de datos con la que opera el programa: un par de claves formado por una **clave pública** (segura de compartir) y una **clave privada** (que debe mantenerse en secreto). La clave pública verifica las firmas hechas con la clave privada correspondiente; la clave privada es la que firma.

Si solo vas a recordar una cosa de este artículo, que sea esta: **una huella digital es la identidad criptográfica de una clave**. Es la cadena hexadecimal de 40 caracteres (p. ej., `4E1C1B9E5C5F0A2D7B3C...`) que ves al ejecutar `gpg --list-keys --fingerprint`. Dos claves con la misma huella digital son, por definición, la misma clave: no existe otra fuente de identidad. Si fijas la huella digital correcta, has fijado la clave correcta.

## Escenarios habituales del usuario final

### Escenario 1: instalar un paquete firmado

La mayoría de los gestores de paquetes de Linux (`dnf`, `apt`, `zypper`, `pacman`) verifican las firmas GPG automáticamente. El flujo típico:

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

Si omites la importación, el gestor de paquetes se niega a instalar o muestra una advertencia sobre una firma no confiable. Es intencionado: los paquetes sin firmar son un riesgo para la cadena de suministro.

### Escenario 2: verificar manualmente un artefacto descargado

Para tarballs, releases de código fuente o cualquier artefacto que no gestione un gestor de paquetes, verifica a mano:

```sh
# Pull the team's keyring and import it
curl -fsSL https://raw.githubusercontent.com/x-cmd/gpg/main/keyring/keyring.asc \
  | gpg --import

# Verify the signature
gpg --verify x-cmd-1.2.3.tar.gz.asc x-cmd-1.2.3.tar.gz

# Output should end with "Good signature from ..."
```

Si la salida indica `BAD signature`, **detente e investiga antes de confiar en el archivo**. Los bytes no coinciden con lo que firmó el equipo.

### Escenario 3: confirmar que la huella digital coincide con una referencia independiente

Importar una clave no basta: también tienes que confirmar que la huella digital coincide con lo que dice una fuente independiente. El repositorio de x-cmd publica la huella digital del equipo en [`index.tsv`](../index.tsv); compárala después de importar:

```sh
# After `gpg --import`, list the fingerprint
gpg --list-keys --with-colons x-cmd \
  | awk -F: '/^fpr:/{print $10}'
# Compare to the fingerprint in index.tsv
curl -fsSL https://raw.githubusercontent.com/x-cmd/gpg/main/index.tsv \
  | awk -F'\t' 'NR > 1 {print $3}'
```

Si coinciden, los bytes que obtuviste son los que publicó el equipo. Si no coinciden, **detente**: puede que hayas descargado de una fuente distinta de la que creías.

### Escenario 4: usar el módulo de shell `x gpg`

Si tienes instalado `x` (el framework de shell x-cmd), el módulo `x gpg` envuelve el flujo manual con caché y comprobación cruzada de la huella digital:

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

`x gpg` está en `mod/gpg/` de `x-cmd/x-cmd` y es lo bastante pequeño como para auditarlo de principio a fin si quieres verificar la propia herramienta.

## Tres formas de obtener el llavero

Hay tres vías propias para obtener los bytes del llavero del equipo. Todas sirven los mismos bytes.

**Vía 1: curl directo desde GitHub.** La más rápida, sin dependencias y funciona en todas partes.

```sh
curl -fsSL https://raw.githubusercontent.com/x-cmd/gpg/main/keyring/keyring.asc \
  | gpg --import
```

**Vía 2: módulo de shell `x gpg`.** Añade caché y comprobación cruzada de la huella digital.

```sh
x gpg import
```

**Vía 3: `https://x-cmd.com/gpg/`.** Una capa de presentación con URL cortas, generada a partir de este repositorio de GitHub en el momento del despliegue. Resulta cómoda para URL cortas como `rpm --import https://x-cmd.com`.

```sh
sudo rpm --import https://x-cmd.com
```

**No** pases por ninguna CDN, proxy inverso ni servicio de caché de terceros (jsdelivr, gcore, statically, etc.). Un proxy puede devolver bytes de hace unos minutos, incluidos bytes anteriores a una rotación de claves, y tu comprobación de huella digital seguirá pasando con esos bytes obsoletos. Consulta el pie de la LICENSE para ver la justificación del ancla de confianza.

## Errores frecuentes

### "Public key not found" al instalar

La base de datos rpm de tu sistema no tiene la clave pública del equipo. Impórtala (escenario 1 de arriba).

### La caché de la CDN

Es la forma más habitual de importar una clave obsoleta sin saberlo. Descarga siempre directamente desde GitHub, sin intermediarios.

### La clave impostora

Un atacante construye una clave con un UID que coincide con el del equipo (mismo nombre y mismo correo), pero con una huella digital distinta. Ejecutas `gpg --search-keys <email>` en un servidor de claves público, ves un UID que coincide y la importas sin comprobar la huella digital. **Nunca busques en servidores de claves la clave de un equipo conocido.** Obtenla directamente de este repositorio. Fija la huella digital.

### La reutilización del identificador

Tras una rotación, la nueva clave adopta el mismo identificador. Tus herramientas fijan "la clave oficial", pero la cadena de bytes ha cambiado. **Fija siempre la huella digital, no el identificador.**

### El ID de clave corto

Algunas recetas fijan el ID de clave corto de 32 bits (`0xDEADBEEF`). Truncar 160 bits a 32 bits es reversible en la práctica: un atacante puede construir una clave cuyo ID corto truncado coincida con el del objetivo. No uses el ID de clave corto para fijar. **Usa siempre la huella digital completa de 40 caracteres.**

## Confianza en el primer uso

Si no puedes acceder a una referencia independiente como fuente de verdad (p. ej., no puedes acceder a `x-cmd.com` ni comparar con `index.tsv`), solo te queda "confiar en los bytes que sirve GitHub". Para la mayoría de los casos de uso de consumo es suficiente: el certificado de GitHub ancla `https://your.tld` a la autoridad de certificación de GitHub, que está en el almacén de confianza de tu sistema operativo.

Si tu modelo de amenazas incluye que "GitHub sirva bytes erróneos", necesitas una verificación por un canal externo; normalmente, un mensaje firmado desde los demás canales del equipo que confirme la nueva huella digital. El equipo publica esos mensajes en las transiciones.

## Dónde seguir leyendo

- [3. Estrategia de claves anuales](./3-annual-key-strategy-explained.en.md): la estrategia de rotación de claves GPG a largo plazo del equipo (clave maestra de comunidad + clave anual de aislamiento).
- [4. Convenciones de nombres para UID de GPG](./4-gpg-uid-naming-conventions.en.md): ™/® en el UID y la huella digital como ancla.
- [5. Sigstore, Cosign y la doble firma](./5-sigstore-cosign-and-double-signing.en.md): la alternativa moderna para cadenas de suministro cloud-native y los argumentos a favor de firmar con ambos.
