# Mente En Contexto — instrucciones para agentes

Este repositorio es la web del canal de YouTube **Mente En Contexto** (@mentecontexto).
Además de la web, aquí vive la **fórmula de contenido** del canal. Cualquier agente que
trabaje en guiones, títulos, ganchos, Shorts, descripciones o ideas de vídeo debe seguirla.

## Al empezar cada sesión

Lee primero `pendientes/contexto-proyecto.md`: es el traspaso con todo lo hecho,
decidido y pendiente. Al terminar una sesión con avances, actualízalo.

## Archivos de referencia (leer antes de crear contenido)

- `pendientes/formula-youtube.md` — análisis de los canales modelo (Luis Finance, Homo Curioso),
  la fórmula extraída, el plan de monetización y los arreglos pendientes del canal.
- `pendientes/kit-ganchos-estructura.md` — banco de ganchos, plantillas de título,
  estructuras (A: 8 niveles, B: pregunta → ¿y si?, C: Short), trucos de retención
  y el prompt base para generar guiones.

## Reglas del canal

1. **Nicho:** historias de dinero, economía e historia. No salir de ahí.
2. **Narrar en "tú":** el espectador es el protagonista.
3. **Vídeos largos de 20–25 min** con la estructura A u B del kit; alternarlas.
4. **Shorts** recortados de un nivel del vídeo largo, remitiendo al vídeo completo.
5. **Datos concretos y verificables:** cifras, nombres, fechas, lugares. Nunca inventar;
   marcar lo dudoso con `[VERIFICAR]` y citar la fuente.
6. **Evitar "contenido no auténtico"** (política de YouTube): cada guion con investigación
   propia, estructura y gancho variados, opinión propia en el cierre. Nada de plantilla
   repetida con otras palabras.
7. **Sin hashtags ajenos al tema** (nada de `#film #yosoydelos7mil #movie`).
8. **No usar la etiqueta `#historias para dormir`** como truco para horas de visualización.
9. Escribir siempre en español.

## Cómo aplicar la fórmula a una idea nueva

1. Elegir 1 gancho del banco (sección 1 del kit).
2. Proponer 5 títulos con las plantillas (sección 2).
3. Armar el esquema con la estructura A o B (sección 3), con datos y fuentes por nivel.
4. Sacar 3–4 Shorts de los niveles (estructura C).
5. Escribir la descripción con capítulos (sección 6 del kit).
6. Pasar la lista "contenido no auténtico" (sección 5) antes de entregar.

Para esto existe el agente `guionista` en `.claude/agents/guionista.md`.

## Objetivo de monetización

1.000 suscriptores + 8.000 horas de vídeo largo en 12 meses (requisitos desde el
1 feb 2027, según la prensa; confirmar en YouTube Studio). La ruta son los vídeos
largos; los Shorts sirven para captar suscriptores.

## La web

`index.html`, `privacidad.html` y `estilo.css` son la web publicada en GitHub Pages.
`pendientes/` y este archivo están excluidos de la web en `_config.yml`.
