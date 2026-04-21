# Sistema de Verificación de Traducciones

## ¿Qué es esto?

Un protocolo automatizado para verificar que las traducciones de la guía "Cómo sacar lo mejor de la IA" sean fieles al español original, con localizaciones culturales correctas para cada país.

## ¿Por qué existe?

Porque un agente que verifica dentro de una conversación larga acumula sesgo de confirmación — declara "limpio" cosas que no lo están. La solución: ejecutar cada verificación en un contexto limpio usando `claude -p` con el protocolo como system prompt.

### Evidencia:
- **Agente en conversación larga**: declaró 18/18 pasos holandeses "limpios" con 0 discrepancias
- **Agente con protocolo en contexto limpio**: encontró 17 discrepancias en 9 pasos, incluyendo un significado invertido y un dato médico incorrecto
- **Conclusión**: contexto limpio + protocolo como system prompt > experiencia acumulada con sesgo

## Archivos

| Archivo | Propósito | Se usa como |
|---------|-----------|-------------|
| `00-protocolo.md` | Punto de entrada — contiene los comandos bash | Guía del operador humano |
| `01-tabla-localizacion.md` | Tablas por idioma + términos prohibidos + plantilla (archivo maestro) | Referencia/respaldo |
| `localizacion/{lang}.md` | Tabla individual por idioma (solo prohibidos + su tabla) | `--append-system-prompt` |
| `02-verificar-index.md` | Instrucciones para verificar el index | `--system-prompt` |
| `03-verificar-paso.md` | Instrucciones para verificar un paso (4 checks por oración) | `--system-prompt` |
| `04-corregir.md` | Instrucciones para corregir discrepancias | `--system-prompt` |
| `05-resumen.md` | Formato del reporte final | Referencia para el reporte |

## Cómo usar — Paso a paso

### 1. Tabla de localización

Cada idioma tiene su tabla individual en `localizacion/{lang}.md` (ej: `localizacion/nl.md`, `localizacion/tr.md`). Contiene los términos prohibidos + la tabla de ese idioma solamente. Esto ahorra ~300 líneas de tokens por llamada vs. el archivo monolítico.

Si necesitas crear una tabla nueva, copiar la PLANTILLA de `01-tabla-localizacion.md` y crear un nuevo archivo en `localizacion/`.

**Sin tabla → no se puede verificar.** El sistema lo bloquea.

### 2. Verificar el index

```bash
cd /home/ubuntu/como-sacar-lo-mejor-de-la-ia

echo "Verificar index. ES: es/index.md Traducción: {idioma}/index.md" | claude -p \
  --system-prompt "$(cat verificacion/02-verificar-index.md)" \
  --append-system-prompt "$(cat verificacion/localizacion/{lang}.md)" \
  --allowedTools "Read"
```

### 3. Verificar pasos 1-18

```bash
for i in 01 02 03 04 05 06 07 08 09 10 11 12 13 14 15 16 17 18; do
  es_file=$(ls es/paso-${i}-*.md)
  tr_file=$(ls {idioma}/{prefijo}-${i}-*.md)

  echo "Verificar paso ${i}. ES: ${es_file} Traducción: ${tr_file}" | claude -p \
    --system-prompt "$(cat verificacion/03-verificar-paso.md)" \
    --append-system-prompt "$(cat verificacion/localizacion/{lang}.md)" \
    --allowedTools "Read"
done
```

Reemplazar `{idioma}`, `{prefijo}` y `{lang}` según el idioma:

| Idioma | Carpeta | Prefijo | Tabla |
|--------|---------|---------|-------|
| Holandés | `nl` | `stap` | `localizacion/nl.md` |
| Turco | `tr` | `adim` | `localizacion/tr.md` |
| Sueco | `sv` | `steg` | `localizacion/sv.md` |
| Alemán | `de` | `schritt` | `localizacion/de.md` |
| Francés | `fr` | `etape` | `localizacion/fr.md` |
| etc. | | | |

**NOTA:** Usar `for i in 01 02 03...18` en vez de `seq -w 1 18` — seq no siempre produce ceros a la izquierda.

### 4. Corregir discrepancias

Si un paso tiene discrepancias, ejecutar el corrector con la lista de errores:

```bash
echo "Corregir paso {N} del {idioma}. Archivo: {idioma}/{prefijo}-{N}-*.md

DISCREPANCIA 1 en L{X}:
  Check: {SIGNIFICADO|COMPLETITUD|ADICIONES|LOCALIZACIÓN}
  ES: '{oración en español}'
  Traducción: '{oración traducida}'
  Problema: {descripción}

DISCREPANCIA 2 en L{Y}:
  ..." | claude -p \
  --system-prompt "$(cat verificacion/04-corregir.md)" \
  --append-system-prompt "$(cat verificacion/localizacion/{lang}.md)" \
  --allowedTools "Read,Edit"
```

### 5. Reverificar después de corregir

**OBLIGATORIO.** Volver a ejecutar el verificador (paso 3) para el paso corregido. Si sigue con errores, repetir paso 4 y 5. Máximo 3 rondas — si no queda limpio, reescribir el archivo completo con `--allowedTools "Read,Edit,Write"`.

### 6. Generar resumen

Después de que los 18 pasos estén limpios, usar el formato de `05-resumen.md` para documentar el resultado y actualizar `PROGRESO.md`.

## Los 4 checks por oración

Cada oración se verifica contra estos 4 criterios:

1. **SIGNIFICADO** — ¿Dice lo mismo que la española? (la idea, no palabra por palabra)
2. **COMPLETITUD** — ¿Tiene TODAS las ideas? ¿Falta algo? (error más común: truncación)
3. **ADICIONES** — ¿Agrega algo que la española no dice? (expansiones de localización son OK)
4. **LOCALIZACIÓN** — ¿Moneda, ciudades, teléfonos, instituciones, leyes adaptadas al país?

## Checks especiales

- **Paso 11**: Verificar que exista la analogía del cáncer y el párrafo de cierre (patrón de omisión frecuente)
- **Paso 18**: Este paso tiene adaptaciones teológicas y culturales intencionales por país — NO debe verificarse como "fiel al español" sino como "fiel al espíritu del español adaptado a cada cultura"
- **Términos prohibidos**: dólares, 911/988/211, El Paso/Austin/Texas, FMLA/IEP/SNAP(ALL-CAPS)/Medicaid/WIC, mg/dL
- **SNAP case-sensitive**: En holandés "snap" = "entiendo" (falso positivo)

## Principios de diseño

1. **Contexto limpio por ejecución.** Cada `claude -p` es independiente. Sin historial. Sin sesgo acumulado.
2. **Protocolo como system prompt.** Las instrucciones no son "algo que puede leer si quiere" — son lo primero que el agente ve.
3. **Solo Read para verificar.** El verificador no puede editar. Solo reporta. Esto separa la detección de la corrección.
4. **Read+Edit para corregir.** El corrector puede editar pero SIEMPRE requiere reverificación después.
5. **Tabla de localización individual.** Un archivo por idioma. Sin tabla, no se verifica.
6. **Reverificación obligatoria.** Corregir y declarar limpio sin reverificar está PROHIBIDO.

## Estado final: 27/27 idiomas verificados ✅

Todos los idiomas completados con protocolo automatizado. ~554 correcciones en pasos 1-17. 10 adaptaciones teológicas completas en paso 18. 27 figuras de orgullo nacional. Ver `PROGRESO.md` para detalle completo.

## Historia

- **v1**: Verificación manual en conversación larga. Problema: sesgo de confirmación, atajos, comparación contra memoria.
- **v2**: Pseudocódigo con checklist y reinicio. Problema: demasiado largo para seguir como guardrails.
- **v3**: Pseudocódigo con funciones detalladas. Problema: buen diseño pero no ejecutable en la práctica.
- **v4**: Archivos md cortos como system prompts + `claude -p` en contexto limpio. **Funciona.**
- **v4.1 (actual)**: Tablas de localización individualizadas (`localizacion/{lang}.md`) para ahorrar tokens. ~300 líneas menos por llamada.

La lección: el mejor protocolo es el que se ejecuta, no el que se diseña.

---

*De gracia recibisteis, dad de gracia. — Mateo 10:8*
