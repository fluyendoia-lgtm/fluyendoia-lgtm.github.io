---
published: false
---

# Contexto del proyecto: Mente En Contexto

Documento de traspaso entre sesiones. **Cualquier agente que empiece una sesión debe leerlo
primero** para no repetir trabajo ni contradecir decisiones ya tomadas.
Última actualización: 29 nov 2026.

## 1. Qué es esto

- **Canal:** Mente En Contexto (@mentecontexto). Curiosidades, economía e historia.
  Al 28 nov 2026: 45 suscriptores, 31 vídeos (sobre todo Shorts).
- **Repositorio:** `fluyendoia-lgtm/fluyendoia-lgtm.github.io`. Es la web del canal
  (GitHub Pages: `index.html`, `privacidad.html`, `estilo.css`) y además guarda la
  fórmula de contenido y las guías para agentes.
- **Objetivo:** monetizar el canal en YouTube (Programa de Socios).

## 2. Mapa de archivos (guías y agentes)

| Archivo | Para qué sirve |
|---|---|
| `CLAUDE.md` | Reglas del canal y pasos para aplicar la fórmula. Se carga solo en cada sesión. |
| `pendientes/contexto-proyecto.md` | Este documento: todo lo hecho y decidido. |
| `pendientes/formula-youtube.md` | Análisis de los canales modelo, fórmula, arreglos pendientes. |
| `pendientes/kit-ganchos-estructura.md` | Ganchos, títulos, estructuras A/B/C, retención, prompt base, ejemplo Mansa Musa. |
| `.claude/agents/guionista.md` | Agente `guionista`: de una idea a títulos, ganchos, esquema, Shorts y descripción. |
| `_config.yml` | Excluye `CLAUDE.md`, `pendientes/` y `guiones/` de la web pública. |
| `guiones/` (aún no existe) | Donde el guionista guarda los guiones: `guiones/AAAA-MM-DD-titulo-corto.md`. |

Agentes creados hasta ahora: **solo `guionista`**.

## 3. Lo que se analizó (28 nov 2026)

| Canal | Subs | Vídeos | Formato | Vistas típicas |
|---|---|---|---|---|
| Mente En Contexto | 45 | 31 | Shorts + largos de 2–6 min | Shorts 100–1.300; largos 1–14 |
| Homo Curioso (@HomoCurioso-ES) | 21,1 K | 101 | Largos 16–31 min, casi a diario | 3 K – 709 K |
| Luis Finance (@LuisFinance34) | 15,4 K | 106 | Largos ~24 min, cada 2–3 días | 3 K – 337 K |

- **Luis Finance:** escena en "tú" → 8 "Niveles" de ~3 min → personajes con nombre y cifras →
  giro → pregunta + encuesta. Plantillas: "Cómo te trata X según tu dinero", "POV… solo uno es
  libre", "A vs B: quién es más rico".
- **Homo Curioso:** pregunta personal → romper la idea común → tres "¿y si…?" → ciencia →
  8–10 puntos. Usa `#historias para dormir` en todos sus vídeos.
- **Lo común:** hablar de "tú", un solo tema repetido, estructura fija, datos concretos,
  vídeos largos y constantes.
- **No se pudo ver:** miniaturas (i.ytimg.com bloqueado), retención, ingresos, guiones
  (las páginas de vídeo piden verificación anti-bots).

## 4. Decisiones tomadas

1. **Nicho:** historias de dinero, economía e historia, narradas en "tú".
2. **Base del formato:** estructura de 8 niveles de Luis Finance + títulos tipo pregunta de
   Homo Curioso. Alternar estructuras A y B.
3. **Vídeo largo es la prioridad** (20–25 min, ≥2 por semana). Shorts (1 al día) recortados de
   los niveles, para captar suscriptores.
4. **No usar `#historias para dormir`** como base ni como truco: es zona de riesgo de
   desmonetización. Sí aprovechar la narración calmada y los vídeos largos.
5. **Cada guion con investigación propia**, fuentes y opinión propia, para no caer en
   "contenido no auténtico".
6. Quitar hashtags ajenos (`#film #yosoydelos7mil #movie`) y corregir títulos cortados.

## 5. Monetización (datos de prensa, confirmar en YouTube Studio)

- Hasta el 31 ene 2027: 1.000 subs + 4.000 h de vídeo largo (12 meses) o 10 M vistas de
  Shorts (90 días).
- **Desde el 1 feb 2027:** 1.000 subs + **8.000 h** o **20 M** vistas de Shorts. No afecta a
  quien ya esté dentro.
- Plan realista: apuntar a la meta de 2027. 8.000 h ≈ 60.000 vistas de vídeos largos con
  ~8 min vistos por vista. Las horas de Shorts no cuentan.
- Nivel intermedio (membresías, Super Thanks, Shopping) con 500 subs; las fuentes no
  coinciden sobre si cambia en 2027.
- Riesgo principal: política de "contenido no auténtico" (jul 2025) y "contenido
  insatisfactorio" (2026) contra vídeos en serie o con plantilla.

## 6. Entorno y accesos

- Entorno de Claude Code: **"fluyendoia-lgtm.github.io"** (personal), con acceso a
  `www.youtube.com` y `youtube.com`. Permite leer páginas de canal y feeds RSS.
- GitHub: el acceso de escritura se arregló el 29 nov 2026 (reinstalar la app de Claude y
  reconectar GitHub). Si vuelve a dar 403, repetir esos pasos.
- PR #1 (fórmula, kit, CLAUDE.md, guionista) fusionado en `main` el 29 nov 2026.

## 7. Próximos pasos

- [ ] Escribir el primer guion completo con el `guionista` (propuesta: Mansa Musa,
      ya hay 4 Shorts que encajan como niveles).
- [ ] Aplicar los arreglos rápidos del canal (hashtags, títulos cortados, descripción).
- [ ] Revisar miniaturas de los canales modelo cuando se pueda acceder a ellas.
- [ ] Decidir qué es "nuestro núcleo" y cómo encaja esta fórmula ahí (el usuario lo
      mencionó; no está definido en el repositorio).
- [ ] Mantener este documento al día al final de cada sesión.
