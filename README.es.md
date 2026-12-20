# ARA 3159 · Planificador de muelles

![ARA 3159](docs/banner.svg)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

Programar camiones por llegada en el primer muelle libre y calcular la espera.

El `agent.py` original de la primera versión de este repositorio se **mantuvo sin cambios**; este complemento añade la interfaz web, READMEs trilingües separados, changelog, licencia, banner y pruebas de la interfaz.

## Interfaz web

Abre `index.html` en el navegador (o el sitio de GitHub Pages cuando se publique). Edita las filas, pulsa **Calcular** y lee las decisiones. Las filas y la preferencia de idioma quedan solo en tu navegador (`localStorage`); sin cuenta y nada se envía.

## Campos de entrada

| JSON | Campos de entrada | |
|---|---|---|
| `truck` | Camión | texto no vacío |
| `arrival_min` | Llegada (min) | entero ≥ 0 |
| `duration_min` | Duración (min) | entero positivo |
| `docks` | Muelles | entero positivo |

## Cómo ejecutar

```sh
python agent.py --lang es input.json
python agent.py --schema
python agent.py --lang es --jsonl < batches.jsonl
node tests/run.mjs
```

## GitHub Actions

Aún no están en este repositorio: `examples/`, pruebas Python (`test_agent.py`) y workflow de CI. Atención: `python agent.py --example` espera `examples/input.json`, así que fallará hasta que se añadan los ejemplos. Se preparó un workflow de CI sugerido por separado para revisión y aún no está publicado.

## Límites honestos

Es una calculadora determinista pequeña, no un sistema de inventario: no se conecta a ningún ERP, transportista o marketplace, no valida contra stock real, y las decisiones valen lo que valgan las filas escritas. Los valores monetarios son centavos enteros donde el campo lo indica.
