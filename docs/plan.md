# Plan — Interfaz Gmail / plataforma demo Norventis

## Estado

- Base subida desde la demo creada en Muse (`plataforma-interactiva-norventis`), exportada a `index.html` estático autocontenido.
- Pantallas: Hoy, Bandeja, Agentes, Automatizaciones, Aprobaciones, Resultados, Presentación 90 s.
- Datos ficticios etiquetados; caso Sabadell/Rubí inventado. Sin backend, sin cuentas, sin datos reales.

## Siguientes pasos (Codex, Superpowers)

1. **Validar en local**: abrir `index.html`, grabar un vídeo de prueba de 60–90 s y anotar fricciones.
2. **Estructurar si crece**: migrar a Vite + React + TypeScript + Tailwind (+ shadcn/ui, Radix, Lucide, Inter) manteniendo la estética cálida crema/terracota/salvia y los datos mock tipados.
3. **Sectores**: procuradores/despachos, gestorías/asesorías, inmobiliarias, clínicas, talleres — ejemplos y automatizaciones por sector.
4. **Despliegue**: Vercel como sitio estático (preset Other); dominio `demo.norventis.es` solo tras validación.
5. **Conexión real (futuro)**: enlazar con Norventis AI / copiloto anti-errores solo con datos y permisos reales revisados; nunca en la demo pública.

## Prompt para Codex

```text
Lee este repo (Sndkno/Interfaz-gmail). La base es index.html: la plataforma demo
interactiva de Norventis creada en Muse, con pantallas Hoy, Bandeja, Agentes,
Automatizaciones, Aprobaciones, Resultados y Presentación 90s, caso ficticio
Sabadell/Rubí y selector de sector.

Usa Superpowers (brainstorming si falta diseño, writing-plans, implementación
con tests). Objetivo: dejarla lista para grabar vídeos comerciales y desplegar
en Vercel (demo.norventis.es), trabajando en local.

Reglas: datos 100% ficticios etiquetados, estética cálida crema/terracota/salvia,
botones grandes, legible en móvil y grabación vertical/horizontal, sin promesas
garantizadas, sin conectar cuentas ni datos reales sin mi aprobación.
Si migras a Vite/React/TS, conserva pantallas, textos y flujo actuales como base.
Entrega: proyecto funcionando en local, build verde si aplica, README actualizado
y comandos exactos de despliegue en Vercel. No publiques nada sin mi OK.
```

## Checklist antes de publicar

- [ ] Sin datos reales ni nombres de clientes.
- [ ] Etiqueta de demo/datos ficticios visible.
- [ ] Sin promesas de ahorro garantizado (supuestos declarados).
- [ ] Probado en móvil y en grabación.
- [ ] Dominio y analítica decididos.
