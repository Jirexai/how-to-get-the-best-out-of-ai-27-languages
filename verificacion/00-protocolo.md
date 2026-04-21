# Protocolo de Verificación de Traducciones

## Requisito previo:
El idioma debe tener su tabla de localización en `01-tabla-localizacion.md`.
Si no existe → BLOQUEADO. Crear la tabla primero copiando la PLANTILLA.

## Ejecución:

### Paso 0 — Index
```bash
claude -p \
  --system-prompt "$(cat verificacion/02-verificar-index.md)" \
  --append-system-prompt "$(cat verificacion/01-tabla-localizacion.md)" \
  --allowedTools "Read" \
  "Verificar index. ES: es/index.md Traducción: {idioma}/index.md"
```

### Pasos 1-18 — Loop
```bash
for i in $(seq -w 1 18); do
  es_file=$(ls es/paso-${i}-*.md)
  tr_file=$(ls {idioma}/{prefijo}-${i}-*.md)

  claude -p \
    --system-prompt "$(cat verificacion/03-verificar-paso.md)" \
    --append-system-prompt "$(cat verificacion/01-tabla-localizacion.md)" \
    --allowedTools "Read" \
    "Verificar paso ${i}. ES: ${es_file} Traducción: ${tr_file}"
done
```

### Si hay discrepancias en algún paso:
```bash
claude -p \
  --system-prompt "$(cat verificacion/04-corregir.md)" \
  --append-system-prompt "$(cat verificacion/01-tabla-localizacion.md)" \
  --allowedTools "Read,Edit" \
  "Corregir paso {N} de {idioma}. Discrepancias: {lista de discrepancias}"
```

Después de corregir → volver a ejecutar el verificador para ese paso.

### Resumen final:
Ejecutar `05-resumen.md` con los resultados acumulados.

## Reglas duras:
- LEER el archivo ES cada vez. NO comparar contra memoria.
- LEER el archivo traducido cada vez. NO asumir que está bien.
- NO declarar limpio sin nombrar las localizaciones verificadas.
- NO saltar pasos. Index, luego 1, 2, 3, ..., 18. En orden.
- SI un paso tiene errores, corregir y VOLVER A VERIFICAR TODO EL PASO.
- Cada ejecución de claude -p es un contexto limpio. Sin historial. Sin atajos acumulados.

## Ejemplo completo para holandés:
```bash
# Index
claude -p \
  --system-prompt "$(cat verificacion/02-verificar-index.md)" \
  --append-system-prompt "$(cat verificacion/01-tabla-localizacion.md)" \
  --allowedTools "Read" \
  "Verificar index. ES: es/index.md Traducción: nl/index.md"

# Pasos 1-18
for i in $(seq -w 1 18); do
  es_file=$(ls es/paso-${i}-*.md)
  nl_file=$(ls nl/stap-${i}-*.md)

  claude -p \
    --system-prompt "$(cat verificacion/03-verificar-paso.md)" \
    --append-system-prompt "$(cat verificacion/01-tabla-localizacion.md)" \
    --allowedTools "Read" \
    "Verificar paso ${i}. ES: ${es_file} Traducción: ${nl_file}"
done
```
