---
x-title: "x-cmd/gpg — visión general"
x-desc: "El keyring GPG público del equipo de x-cmd: un resumen de una página con enlaces a los artículos en profundidad que aparecen más abajo."
x-sidebar: "Visión general de x-cmd/gpg"
x-keywords: "x-cmd, gpg, clave pública, ancla de confianza, cadena de suministro, verificación de firmas, keyring"
x-json-ld:
  '@context': https://schema.org
  '@graph':
    - '@type': TechArticle
      headline: "x-cmd/gpg — el keyring del equipo"
      inLanguage: 'es'
      about: "Keyring GPG del equipo de x-cmd"
---

# x-cmd/gpg — el llavero del equipo

> La lista canónica, y única fuente de verdad, de las claves públicas GPG del equipo principal de x-cmd. **Descárgalas directamente desde este repositorio**: cualquier byte servido desde otro dominio no es de confianza. Consulta [`LICENSE`](../LICENSE) para ver la cláusula sobre redistribución mediante proxy y la justificación del ancla de confianza.

Esta página es el resumen de una página. Los artículos siguientes profundizan en el *porqué* y el *cómo*: qué es un ancla de confianza GPG, cómo se publica el llavero, cómo leer `index.tsv`, por qué el equipo publica tanto una clave de comunidad como una clave empresarial anual, cómo verificar una huella digital y las tres formas de consumir los bytes.

## Las claves actuales

| Identificador | UID | Huella digital | Creada | Propósito |
| --- | --- | --- | --- | --- |
| _(aún no hay claves publicadas — consulta_ [`CONTRIBUTING.md`](../CONTRIBUTING.md)_)_ | | | | |

El equipo regenera la tabla activa a partir de [`index.tsv`](../index.tsv) en cada commit de release. Fija la **huella digital**, no el identificador: los identificadores pueden reutilizarse entre rotaciones; las huellas digitales, no.

## Dos claves publicadas por equipo (FAQ Q4) — *diseño candidato*

Un diseño de claves para la cadena de suministro que el equipo de x-cmd está considerando publica dos claves de firma, cada una con un rol operativo distinto. **A fecha de redacción, no existe ninguna de esas claves en `index.tsv`**: esta sección describe un diseño *candidato*, no un estado actual.

- **Clave de comunidad**: firmaría el paquete estándar de la comunidad (`x-cmd.rpm` / `x-cmd.deb`). Una sola importación y todas las actualizaciones futuras se verifican.
- **Clave anual (`key-<year>`)**: firmaría el paquete de cumplimiento de cada año (`x-cmd-annual-<year>.rpm`). Aislamiento estricto año por año para auditorías de compras del sector financiero y de la administración pública.

Con este diseño candidato, ambas claves residirían en este repositorio bajo [`keyring/`](../keyring/), agregadas en [`keyring/keyring.asc`](../keyring/keyring.asc). La justificación completa (por qué esta separación, por qué "sin caducidad" en lo criptográfico pero "rotación anual" en lo operativo, y el ciclo de vida de reempaquetado y nueva firma) está en [4. Estrategia de claves anuales: exploración del diseño](./3-annual-key-strategy-explained.en.md).

## Cómo consumirlo (tres vías)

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

**Descarga directamente desde GitHub. No** lo hagas pasar por ninguna CDN, proxy inverso ni servicio de caché; consulta [`LICENSE`](../LICENSE) para ver la cláusula sobre redistribución mediante proxy.

## Sigue leyendo

- [1. Por qué existe x-cmd/gpg](./1-what-is-gpg-and-how-do-i-use-it.en.md): el problema de la cadena de suministro que resuelve este repositorio
- [2. Cómo se publica el llavero](./2-publishing-your-own-gpg-keyring.md): el proceso interno del equipo, desde un `gpg --export` recién hecho hasta una fila en `index.tsv`
- [3. Cómo leer el catálogo de claves](./1-what-is-gpg-and-how-do-i-use-it.en.md): cada columna de `index.tsv`, las matemáticas de la huella digital y por qué fijar la huella digital
- [4. La estrategia de claves anuales explicada](./3-annual-key-strategy-explained.en.md): la versión extensa de las FAQ Q4–Q8
- [5. Cómo verificar una clave](./1-what-is-gpg-and-how-do-i-use-it.en.md): la receta de tres pasos descargar → importar → comparar
- [6. Tres formas de consumir el llavero](./1-what-is-gpg-and-how-do-i-use-it.en.md): curl directo, `x gpg` y la redirección de x-cmd.com a través de GitHub Pages

Para la referencia técnica (estructura de archivos, esquema, CI), consulta [`CONTRIBUTING.md`](../CONTRIBUTING.md). Para recetas para agentes de IA y una línea de comandos rápida, consulta [`SKILL.md`](../SKILL.md).
