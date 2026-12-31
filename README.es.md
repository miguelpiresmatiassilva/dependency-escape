# Dependency-escape 🔓

[English](README.md) · [Português](README.pt-BR.md) · [日本語](README.ja.md) · [Español](README.es.md) · [Français](README.fr.md) · [简体中文](README.zh-CN.md)

Skill para que las IAs investiguen las dependencias de un proyecto — bibliotecas, frameworks, servicios de pago, imágenes Docker, actions de CI — y propongan alternativas **gratuitas, open source o menos restrictivas**, con compatibilidad, esfuerzo de cambio y riesgo evaluados antes de cualquier modificación.

Todo proyecto acumula dependencias que cobran alquiler: la suscripción que superó el plan gratuito, la licencia que cambió y se volvió una trampa, la biblioteca abandonada hace 3 años, el paquete gigante para usar una sola función. Esta skill encuentra esas dependencias, clasifica cada una y entrega un plan de cambio ordenado — desde "bórrala, lo nativo ya lo hace" hasta la migración grande, paso a paso.

## Cómo usar

Instala la skill en tu IA (Claude, Muse, Copilot, Cursor...) y manda el disparador con el enlace del repositorio o la carpeta del proyecto:

```
/deps https://github.com/usuario/proyecto
/deps ./mi-proyecto
```

Eso es todo. La IA inventaría las dependencias (package.json, requirements, Cargo, go.mod, Dockerfile, workflows...), clasifica cada una — 💸 de pago, 🔒 restrictiva, 💀 abandonada, 🐘 pesada, ⚠️ riesgosa o ✅ saludable —, investiga alternativas verificadas y entrega el informe con nota por dependencia y plan de cambio.

También funciona sin disparador: "analiza las dependencias de este proyecto" o "¿hay alternativa gratuita para esto?" activan la skill igual.

## Lo que enseña la skill

- **Inventario completo** — 13 ecosistemas (JS, Python, Rust, Go, Java, PHP, Ruby, .NET, Flutter, Elixir, Docker, CI), dependencias directas y transitivas, declaradas y no usadas, y servicios externos de pago que no aparecen en el archivo de dependencias.
- **Clasificación con criterio** — de pago, restrictiva, abandonada, pesada, riesgosa o saludable, con licencias explicadas en lenguaje práctico: permisiva, copyleft débil, copyleft fuerte, source-available (que no es open source de verdad) y sin licencia.
- **Alternativa solo verificada** — existe, está viva, licencia leída en el archivo, cubre el uso real del proyecto. Sin verificación, no propone. Sin alternativa buena, lo dice.
- **Compatibilidad antes que entusiasmo** — API, versión/runtime, licencia, esfuerzo de cambio de XS a XL, riesgo de lo que puede romperse en silencio y cómo probarlo.
- **Nota por dependencia** — de 0 a 10 con descuento justificado, y las tres peores destacadas para que el promedio no esconda el problema.
- **Plan de cambio ordenado** — cada paso es un PR separado y comprobable. Nunca "cambia todo de una vez".

## Límite honesto

La skill **propone, no cambia sola**: una alternativa no es un cambio automático, y todo cambio exige pruebas en el proyecto antes de producción. Nota y esfuerzo son estimaciones fundamentadas en el código — lee archivos, no ejecuta el proyecto ni mide rendimiento. Una alternativa gratuita puede costar tiempo de mantenimiento que el plan de pago incluía; el informe muestra la ganancia y el costo escondido, y decide el dueño del proyecto. Precio, licencia y actividad se confirman en la fuente, en la fecha del análisis — y cambian, así que confírmalos de nuevo antes de ejecutar el plan.

## Archivos

- `SKILL.md` — la skill completa: disparador `/deps`, inventario, clasificación, investigación de alternativas, compatibilidad, nota y formato del informe.
- `exemplo-relatorio.md` — informe de ejemplo en un proyecto ficticio, mostrando el formato de entrega.

## Licencia

MIT — úsala, cópiala y mejórala libremente.

Hecho por [Miguel Pires](https://github.com/miguelpiresmatiassilva) · TexWeb
