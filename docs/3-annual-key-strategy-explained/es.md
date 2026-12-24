---
x-title: "Estrategia de claves anuales: exploración de diseño"
x-desc: "Un diseño que el equipo de x-cmd está valorando: la división en dos claves (comunidad + anual), por qué «sin caducidad» en lo criptográfico pero «rotación anual» en lo operativo, y el ciclo de reempaquetado y nueva firma para usuarios que necesiten que un artefacto antiguo se vuelva a firmar con la clave del año en curso. **Solo exploratorio: aún no implementado.**"
x-sidebar: "Estrategia de claves anuales: exploración de diseño"
x-keywords: "clave anual, empresa, cadena de suministro, sin caducidad, rotación, reempaquetado, nueva firma, lts, aislamiento anual, key-2026, exploración de diseño"
x-json-ld:
  '@context': https://schema.org
  '@graph':
    - '@type': TechArticle
      headline: "Estrategia de claves anuales: exploración de diseño"
      inLanguage: 'es'
      about: "Estrategia de claves para la cadena de suministro de x-cmd, en fase de exploración"
---

# Estrategia de claves anuales: exploración del diseño

> **Estado: exploratorio.** A fecha de redacción, el equipo de x-cmd aún no ha adoptado un pipeline de release con varias claves. Este artículo recorre un diseño *candidato* (cómo sería la separación en dos claves, por qué "sin caducidad" en lo criptográfico pero "rotación anual" en lo operativo es una forma defendible y cómo funcionaría el ciclo de vida de reempaquetado y nueva firma) y se ofrece como análisis, no como descripción de lo que hay hoy en producción. Lee el resto del artículo como "si adoptáramos este diseño, así se comportaría y estas serían las contrapartidas que generaría".

El diseño candidato tiene dos partes que a primera vista resultan inusuales: dos claves publicadas en lugar de una, y una de ellas rotada cada año natural pero configurada criptográficamente para no caducar nunca. Este artículo es el análisis en versión extensa. Explica por qué el diseño tendría esa forma, de qué protege cada decisión de diseño y dónde quedarían los huecos intencionados.

## El modelo de dos claves (candidato)

Con este diseño, cada release distribuiría dos artefactos firmados:

| Artefacto                         | Firmado con       | Propósito                                                            |
| ---                               | ---               | ---                                                                  |
| `x-cmd.rpm` / `x-cmd.deb`         | Clave `official`  | Edición de comunidad. Una sola importación y todas las actualizaciones futuras se verifican en silencio. |
| `x-cmd-annual-<year>.rpm` / `.deb`| Clave `key-<year>` | Edición de cumplimiento. Aislamiento anual para auditorías financieras y de la administración pública. |

Ambas claves residirían en este repositorio bajo `keyring/`, ambas documentadas en `index.tsv` y ambas agregadas en `keyring/keyring.asc`. El diseño contempla publicar las dos porque las dos audiencias tienen modelos de amenazas y restricciones operativas distintos: agruparlas en una sola clave obligaría a una audiencia a aceptar las contrapartidas de la otra.

La edición de comunidad se optimizaría para **actualizaciones sin fricción**. El usuario instala el paquete una vez, se importa la clave maestra y todos los paquetes posteriores (parches de seguridad, versiones menores y subidas de versión) se verifican en silencio sin intervención del usuario. No habría la tarea de "renueva tu clave cada año" ni un momento ligado al calendario en el que un host desatendido empiece de pronto a fallar en las comprobaciones de firma.

La edición anual se optimizaría para una **auditabilidad estricta año por año**. Un equipo financiero o de la administración necesita poder afirmar que "todo lo que desplegamos en 2026 se firmó con la clave de aislamiento de 2026, y esa clave nunca firmó nada de 2025 ni de 2027". El coste es una rotación de clave al año; el beneficio, un rastro de auditoría limpio por año.

## "Sin caducidad" en lo criptográfico, "anual" en lo operativo

La parte más contraintuitiva del diseño es la caducidad de la clave anual: no tendría **ninguna**. Criptográficamente, la clave privada se configuraría para no caducar nunca. Operativamente, se trataría como si hubiera caducado: la clave privada `key-2026` solo firma artefactos de 2026 y, al cambiar de año, la mitad privada se "sella" (queda inutilizable para nuevas firmas) y `key-2027` toma el relevo.

Dos fuerzas contrapuestas lo motivan:

### La higiene criptográfica quiere una caducidad estricta

La práctica estándar de GPG es fijar una fecha de caducidad en la clave para que, en el peor caso de que se vea comprometida, el daño esté acotado en el tiempo. Pasada la caducidad, ni siquiera un atacante en posesión de la clave privada puede falsificar firmas que los clientes acepten (suponiendo que el cliente compruebe la caducidad).

### Operaciones detesta una caducidad estricta en producción

En un entorno empresarial, una caducidad estricta crea un límite de SLA rígido. En cuanto la clave caduca, todos los hosts con un artefacto firmado con ella empiezan a fallar en `gpg --verify` durante los análisis de seguridad rutinarios, incluso los que están a mitad de una actualización, a mitad de un rollback o simplemente desatendidos. Una alerta de "clave caducada" a las 2 de la madrugada de un domingo en un entorno de producción desatendido es un incidente de guardia a punto de ocurrir y una disputa por créditos de servicio a punto de presentarse.

### El compromiso que se está valorando

El diseño toma lo mejor de ambos: **sin caducidad criptográfica y con aislamiento operativo estricto**. La clave privada `key-2026` nunca caducaría a efectos del protocolo; los clientes con artefactos instalados a ambos lados del cambio 2026 → 2027 seguirían verificando los dos. Pero la mitad privada se sella físicamente a final de año para que no pueda firmar nada nuevo, y una `key-2027` recién creada se ocupa de los artefactos de 2027. El rastro de auditoría de cada año se mantiene limpio porque ningún artefacto se firma con ambas claves.

Los consumidores verificarían artefactos a ambos lados de la rotación sin toparse nunca con un error de "clave caducada", y el registro de auditoría de cada año indica sin ambigüedad qué clave firmó qué.

## Por qué no 398 / 397 / 380 días

Estas cifras, en particular 398, están ligadas al ecosistema de la Web PKI (certificados SSL/TLS). El CA/Browser Forum acortó la vida de los certificados TLS públicos a lo largo de 2026 hasta menos de 200 días. La firma de código es un ecosistema aparte y no está sujeta a ese calendario, pero reutilizar la antigua cifra de 398 días en un contexto de firma de código parece un copiar y pegar del estándar equivocado. Un revisor de seguridad atento interpretaría en la revisión general que "el equipo no entiende qué estándares se aplican a qué".

Un límite limpio por año natural (`365 days` en términos de negocio, "sin caducidad" en lo criptográfico) se percibe como deliberado e intencionado. Además, encaja con la forma en que los equipos de compras del sector financiero y de la administración ya estructuran sus ciclos anuales de auditoría: la rotación técnica coincide con el ejercicio, lo que permite explicar la rotación a las partes interesadas no técnicas.

## Las claves antiguas siguen disponibles tras la rotación

Si la automatización de un consumidor elimina la antigua clave anual al cambiar de año, todos los hosts que tengan instalado un artefacto anterior empezarán a fallar en sus análisis diarios de firmas ("signed-by-key unknown"), y un análisis de seguridad rutinario se convierte en una caída de producción.

La postura neutral del diseño: el repositorio publica tanto la clave actual (en `keyring/`) como todas las claves anuales históricas (en `keyring/archive/`). Los consumidores pueden verificar artefactos a ambos lados de la rotación sin toparse nunca con un error de "falta la clave". Es la autonomía que dejamos al usuario: el papel del equipo termina en "poner los bytes a disposición"; el operador decide la política local.

Si un régimen de cumplimiento concreto exige purgar las claves históricas en algún momento, es una decisión que el operador toma en sus propios hosts; el equipo no toma postura. La responsabilidad por la "incompatibilidad con tu cumplimiento" es del operador que tomó la decisión.

## Ciclo de vida de reempaquetado y nueva firma (en estudio)

Un cliente empresarial quiere instalar en 2027 un artefacto de la época de 2025. La firma original del artefacto se hizo con `key-2025`, que puede que haya importado o no. Aunque la tenga, quizá quiera que el artefacto se vuelva a firmar con `key-2027` para que su registro de auditoría de 2027 quede limpio.

El diseño lo permite mediante el **ciclo de vida de reempaquetado y nueva firma**: un artefacto antiguo se puede volver a firmar con la clave del año en curso sin recompilar ni modificar el binario original. El workflow de CI ejecutaría `rpmsign --addsign` sobre el asset de la release existente para estampar una nueva cabecera de firma; los bytes del interior del paquete no cambian. El paquete refirmado se publicaría como un artefacto nuevo y ambas versiones (la original firmada con key-2025 y la refirmada con key-2027) permanecen en el historial de releases.

### Nueva firma bajo demanda

Las compilaciones antiguas refirmadas se alojarían públicamente junto a las versiones con la firma original, para que los consumidores elijan la que corresponda a las claves que han importado.

El equipo no volvería a firmar de forma proactiva cada artefacto histórico en cada ciclo de releases. Cualquiera puede verificar cualquier artefacto histórico con la clave histórica correspondiente de `keyring/archive/`: es el comportamiento por defecto de GPG y no requiere ninguna acción del equipo. Los clientes que quieran que el equipo asuma el trabajo de volver a firmar pueden solicitar artefactos concretos a través de los canales de soporte del equipo; que se haga una nueva firma concreta, y con qué rapidez, depende de la relación de mantenimiento con ese cliente.

## Cómo se *reflejaría* en `index.tsv` (ilustrativo)

El diseño de dos claves residiría por completo en el manifiesto del repositorio. **La tabla siguiente es solo ilustrativa: hoy no existe ninguna fila así en `index.tsv`.** Sirve para mostrar qué aspecto tendría el esquema si el equipo adoptara el diseño:

```tsv
handle          uid              fingerprint    created     purpose
official        <uid>            <fingerprint>  <date>      release-signing,package-signing
key-2026        <uid>            <fingerprint>  <date>      package-signing-yearly
key-2027        <uid>            <fingerprint>  <date>      package-signing-yearly
```

Con este diseño, `key-2025` y los años anteriores pasarían a `keyring/archive/` una vez rotadas.

Un consumidor que quiera verificar `x-cmd-annual-2026.rpm`:

```sh
# Pull the 2026 annual key directly
curl -fsSL https://raw.githubusercontent.com/x-cmd/gpg/main/keyring/key-2026.asc \
  | gpg --import

# Confirm the fingerprint matches index.tsv
awk -F'\t' '$1=="key-2026" { print $3 }' index.tsv

# Verify the package
rpm -K x-cmd-annual-2026.rpm
```

Un consumidor que quiera verificar tanto `x-cmd.rpm` (comunidad) como `x-cmd-annual-2026.rpm` (cumplimiento):

```sh
# Pull both keys via the aggregate
curl -fsSL https://raw.githubusercontent.com/x-cmd/gpg/main/keyring/keyring.asc \
  | gpg --import

# Verify both packages
rpm -K x-cmd.rpm
rpm -K x-cmd-annual-2026.rpm
```

## Qué leer a continuación

- [5. Cómo verificar una clave](./1-what-is-gpg-and-how-do-i-use-it.en.md): la receta de tres pasos descargar → importar → comparar, con los errores de la clave impostora y la caché de CDN señalados.
- [6. Tres formas de consumir el llavero](./1-what-is-gpg-and-how-do-i-use-it.en.md): curl directo, `x gpg` y la redirección de x-cmd.com a través de GitHub Pages.
- [7. Firmar un RPM con GPG](./2-publishing-your-own-gpg-keyring.md): el tutorial práctico de `rpmsign` que el ciclo de reempaquetado y nueva firma descrito arriba invocaría en el momento de la release.
