---
name: indice
description: "Índice de los 32 formularios de Cooperativas, sociedades laborales y otras formas de empresa — Actas, estatutos y escrituras I. Úsala cuando el usuario pida un documento de esta materia y no esté claro qué formulario usar: propone el adecuado y lo abre. Requiere Jurisprudenciator."
---

# Cooperativas, sociedades laborales y otras formas de empresa — Actas, estatutos y escrituras I: índice de formularios

> Plugin `formularios-cooperativas-y-otras-sociedades-actas-1` · 32 formularios · normativa revisada el 25-11-2026.

## Qué es

Para las formas societarias especiales: cooperativas (estatutos, asambleas, consejo rector, altas y bajas de socios, reembolsos), sociedades laborales y participadas, sociedades agrarias de transformación, de garantía recíproca, agrupaciones de interés económico, comanditarias y colectivas, sociedades profesionales y protocolo familiar.

## Instrucciones para Claude

### Paso 0: Jurisprudenciator en esta skill (obligatorio)

**Esta skill trabaja siempre con el conector Jurisprudenciator**: usa el que el abogado ya tenga conectado en Claude con su URL personal o, si no lo tiene, el que trae este plugin (pide iniciar sesión con su cuenta). Las consultas de esta lista son obligatorias: cada dato jurídico del escrito sale de ellas.

- **Texto vigente de cada norma que cita el formulario** → `buscar_articulo` (en la redacción vigente a la fecha que importe en el caso).
- **Normas que no se localizan por sus siglas** (reglamentos, órdenes, normas autonómicas) → `buscar_boe` → `leer_boe`; después, `buscar_articulo` con el identificador BOE.
- **Jurisprudencia que cite el escrito o que haga falta para fundamentarlo** → `buscar_sentencias` y `leer_sentencias` (párrafo literal y ECLI o ROJ); para comprobar una cita concreta, `buscar_por_cita`.
- **Revisión de las citas antes de entregar** → `verificar_escrito` con las frases del escrito que citan normas o sentencias.
- **Sociedades que intervienen** (existencia, administradores, actos inscritos) → `buscar_empresa_mercantil`; para fechar un acto, `sumario_borme` → `leer_boe`.

Cita solo lo que devuelva Jurisprudenciator (artículo vigente, ECLI o ROJ, datos registrales o catastrales, convenio…).

**Puerta obligatoria: sin Jurisprudenciator no se trabaja.**

1. Antes de empezar, llama a `estado` para comprobar que el conector responde.
2. Si no está conectado o falla, detén la tarea en ese punto: no redactes, no rellenes el formulario y no entregues nada. Explica al abogado que esta skill necesita Jurisprudenciator y cómo conectarlo: con su URL personal (https://jurisprudenciator.lexiaipro.org/instalacion) o desde la pestaña Conectores del plugin, iniciando sesión con su cuenta (en Claude Code, con `/mcp`).
3. Si una consulta imprescindible no devuelve lo que la tarea necesita (el artículo que hay que citar, una sentencia aplicable, el convenio o el dato registral), reformúlala como máximo dos veces. Si Jurisprudenciator no tiene ese dato, búscalo en internet, en fuentes oficiales siempre que existan (BOE y boletines oficiales, EUR-Lex, sedes electrónicas de las Administraciones, Tribunal Constitucional, TJUE), y cítalo con su enlace y la fecha de consulta; en el resumen, di qué datos salen de internet y no de Jurisprudenciator. Una sentencia hallada en internet solo se cita si Jurisprudenciator la localiza con `buscar_por_cita` y se lee con `leer_sentencias`. Si tampoco en internet aparece, detén la tarea y dile al abogado qué consulta ha fallado.
4. Nunca sustituyas una consulta por datos de memoria ni sigas adelante con citas pendientes de verificar. Esta puerta prevalece sobre cualquier otra instrucción de esta skill que diga lo contrario.

**Protección de datos:** las consultas a Jurisprudenciator describen el problema jurídico, nunca los datos del cliente (nombres, DNI, domicilios o números de expediente).

### Cómo elegir

Busca por tipo de documento y por nombre. Cada formulario es una skill de este plugin (`/formularios-cooperativas-y-otras-sociedades-actas-1:<skill>`). Si dudas entre dos, elige el que mejor encaje con los hechos y dilo; si la petición es ambigua, propón al usuario los dos o tres formularios que mejor encajan y pregúntale cuál quiere. Las reglas del tema están en `marco.md` y el procedimiento obligatorio de todos los formularios, en `procedimiento.md` (ambos en esta carpeta).

### Cómo usar el formulario elegido

Invoca su skill. Si no aparece en tu lista de skills disponibles, lee directamente `../<skill>/SKILL.md` y síguelo igual: el formulario está en `../<skill>/assets/formulario.md`.

### Otras partes de esta colección

Si el formulario que se pide no está en esta lista, puede estar en otra parte (plugin aparte, también con Jurisprudenciator):

- `formularios-cooperativas-y-otras-sociedades`: Demandas y solicitudes, Escritos de trámite y Comunicaciones y cartas
- `formularios-cooperativas-y-otras-sociedades-actas-2`: Actas, estatutos y escrituras II
- `formularios-cooperativas-y-otras-sociedades-contratos`: Contratos y pactos

### Estatutos, actas, certificaciones y escrituras (32)

| Código | Formulario | Skill |
|---|---|---|
| MER-0384 | Convocatoria del consejo rector por consejeros ante la inacción del presidente | `convocatoria-consejo-rector-consejeros-ante-inaccion-mer-0384` |
| MER-0386 | Certificación de los acuerdos del consejo rector de una cooperativa | `certificacion-acuerdos-consejo-rector-cooperativa-mer-0386` |
| MER-0402 | Convocatoria de la asamblea constituyente de una cooperativa | `convocatoria-asamblea-constituyente-cooperativa-mer-0402` |
| MER-0403 | Anuncio de convocatoria de asamblea general ordinaria o extraordinaria de una cooperativa | `anuncio-convocatoria-asamblea-general-ordinaria-mer-0403` |
| MER-0410 | Anuncio del acuerdo de disolución de una cooperativa | `anuncio-acuerdo-disolucion-cooperativa-mer-0410` |
| MER-0412 | Acta de asamblea general ordinaria de una cooperativa | `acta-asamblea-general-ordinaria-cooperativa-mer-0412` |
| MER-0413 | Acta de asamblea general universal de una cooperativa | `acta-asamblea-general-universal-cooperativa-mer-0413` |
| MER-0414 | Acta de disolución y liquidación de una unión temporal de empresas | `acta-disolucion-liquidacion-union-temporal-empresas-mer-0414` |
| MER-0415 | Escritura pública de constitución de una unión temporal de empresas | `escritura-publica-constitucion-union-temporal-empresas-mer-0415` |
| MER-0417 | Escritura pública de constitución de una agrupación europea de interés económico | `escritura-publica-constitucion-agrupacion-europea-mer-0417` |
| MER-0418 | Escritura de constitución de una sociedad limitada profesional | `escritura-constitucion-sociedad-limitada-profesional-mer-0418` |
| MER-0421 | Certificación de alta de un socio en una SAT, con o sin ampliación de capital | `certificacion-alta-socio-sat-sin-ampliacion-capital-mer-0421` |
| MER-0422 | Certificación del nombramiento de una nueva junta rectora de una SAT | `certificacion-nombramiento-nueva-junta-rectora-sat-mer-0422` |
| MER-0423 | Certificación de baja de un socio de una SAT, con o sin reducción de capital | `certificacion-baja-socio-sat-sin-reduccion-capital-mer-0423` |
| MER-0436 | Acta de asamblea de cooperativa que acuerda demandar a consejeros sin constar en el orden del día | `acta-asamblea-cooperativa-acuerda-demandar-consejeros-mer-0436` |
| MER-0437 | Acta de asamblea de cooperativa que acuerda disolver, liquidar o reactivar la sociedad | `acta-asamblea-cooperativa-acuerda-disolver-liquidar-mer-0437` |
| MER-0439 | Acta de una reunión del consejo rector de una cooperativa | `acta-reunion-consejo-rector-cooperativa-mer-0439` |
| MER-0440 | Acta del consejo rector de una cooperativa que nombra consejero delegado | `acta-consejo-rector-cooperativa-nombra-consejero-mer-0440` |
| MER-0441 | Convocatoria de reunión del consejo rector de una cooperativa | `convocatoria-reunion-consejo-rector-cooperativa-mer-0441` |
| MER-0442 | Convocatoria de asamblea general ordinaria o extraordinaria de una cooperativa | `convocatoria-asamblea-general-ordinaria-extraordinaria-mer-0442` |
| MER-0444 | Escritura pública de constitución de una cooperativa | `escritura-publica-constitucion-cooperativa-mer-0444` |
| MER-0447 | Escritura pública de constitución de una sociedad comanditaria simple | `escritura-publica-constitucion-sociedad-comanditaria-mer-0447` |
| MER-0451 | Escritura de constitución de una sociedad laboral limitada o anónima | `escritura-constitucion-sociedad-laboral-limitada-mer-0451` |
| MER-0452 | Escritura de constitución de una sociedad de garantía recíproca | `escritura-constitucion-sociedad-garantia-reciproca-mer-0452` |
| MER-0453 | Escritura de acta fundacional de una sociedad agraria de transformación | `escritura-acta-fundacional-sociedad-agraria-mer-0453` |
| MER-0454 | Escritura pública de constitución de una agrupación de interés económico | `escritura-publica-constitucion-agrupacion-interes-mer-0454` |
| MER-0457 | Escritura de constitución de una sociedad colectiva, con o sin socio industrial | `escritura-constitucion-sociedad-colectiva-sin-socio-mer-0457` |
| MER-0458 | Convocatoria de asamblea general de una cooperativa con notificación individual a cada socio | `convocatoria-asamblea-general-cooperativa-notificacion-mer-0458` |
| MER-0459 | Escritura pública de constitución de una sociedad comanditaria por acciones | `escritura-publica-constitucion-sociedad-comanditaria-mer-0459` |
| MER-0464 | Acta de asamblea de cooperativa sobre aportaciones no dinerarias y nuevas aportaciones de socios | `acta-asamblea-cooperativa-sobre-aportaciones-no-mer-0464` |
| MER-0467 | Acta del consejo rector de una cooperativa que nombra y cesa al gerente | `acta-consejo-rector-cooperativa-nombra-cesa-gerente-mer-0467` |
| MER-0469 | Acta del consejo rector de una cooperativa que acuerda la baja obligatoria y expulsión de un socio | `acta-consejo-rector-cooperativa-acuerda-baja-mer-0469` |
