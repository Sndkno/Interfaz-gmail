# Interfaz Gmail — Plataforma demo Norventis

Base de la plataforma interactiva de Norventis creada en Muse, exportada como sitio estático para trabajar en local con Codex y desplegar en Vercel.

> **Datos 100 % ficticios.** Es una demo comercial/grabable: no contiene datos reales de clientes, correos ni notificaciones. El caso Sabadell/Rubí es un ejemplo inventado.

## Qué incluye

- `index.html` — interfaz completa en un solo archivo (HTML + CSS + JS), sin build.
  Pantallas: Hoy, Bandeja, Agentes, Automatizaciones, Aprobaciones, Resultados y Presentación guiada de 90 s.
  Selector de sector, caso ficticio de incoherencia Sabadell/Rubí, flujo problema → detección → propuesta del agente → aprobación humana → resultado.
- `docs/plan.md` — plan para evolucionarla con Codex (Superpowers) y desplegarla.
- `vercel.json` — configuración mínima de sitio estático.

## Ejecutar en local

Sin instalar nada:

```bash
# opción A: abrir el archivo
open index.html        # macOS
# start index.html     # Windows

# opción B: servidor local (recomendado)
python3 -m http.server 5173
# o: npx serve .
```

Luego abre `http://localhost:5173`.

## Desplegar en Vercel

1. En Vercel: **Add New → Project → Import** este repositorio (`Sndkno/Interfaz-gmail`).
2. Framework Preset: **Other**. Sin build command ni output directory (sitio estático en raíz).
3. Deploy. Dominio sugerido cuando esté validada: `demo.norventis.es`.

No publiques la demo como producto real ni conectes cuentas/datos reales sin revisión previa.

## Trabajar con Codex

Prompt sugerido en `docs/plan.md`. Reglas: mantener datos ficticios etiquetados, estética cálida (crema/terracota/salvia), botones grandes, legible en móvil y grabación, sin promesas garantizadas.
