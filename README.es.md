# Field Atlas · ARA 5998

![demo](assets/demo.gif)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

[![CI](https://github.com/allyxzs/ara5998/actions/workflows/ci.yml/badge.svg)](https://github.com/allyxzs/ara5998/actions/workflows/ci.yml)

<img src="assets/logo.svg" width="84" align="right" alt="Field Atlas logo">

**Catálogo trilingüe de los 98 agentes de la familia ARA 59xx Campo, Agricultura y Vida Rural, con búsqueda y filtros por tema y rol.** Crystal, local-first, trilingual (EN/PT/ES).

## Qué hace

Catálogo trilingüe de los 98 agentes de la familia ARA 59xx Campo, Agricultura y Vida Rural, con búsqueda y filtros por tema y rol. La demo es offline y determinista: misma entrada, misma salida, siempre.

- Busca por número, nombre, tema o rol en cualquiera de los tres idiomas; los filtros se combinan con la búsqueda.
- 98 agentes ara5900–ara5997 más este hub, en 20 temas y 5 roles (Planificador, Organizador, Cronista, Guía, Curador).
- Todo queda en este dispositivo: nada sobre tu propiedad, animales, clientes o ti se envía a ningún lugar.

![Screenshot](assets/print.png)

## Cómo ejecutarlo

Necesitas [Crystal](https://crystal-lang.org/install/) 1.10+ (sin shards, solo stdlib).

```sh
make demo     # deterministic demo
make serve    # web UI + API
make check    # format, specs, demo, chart diff, build
```

Luego abre <http://127.0.0.1:59980> — EN por defecto, PT/ES en el selector (preferencia guardada).

## Ejemplo real (demo determinista)

Entradas (ver `exemplo/entrada.json`):

- **Agentes en el catálogo** = `98.0`
- **Agentes catalogados con nombres reales** = `98.0`
- **Agentes revisados por pasada** = `20.0`
- **Pasadas de revisión planificadas** = `5.0`

Salidas:

- **Agentes aún esperando publicación**: `0.0`
- **Necesario por pasada**: `0.0`
- **Proyección de catalogados**: `98.0`
- **Parte catalogada (%)**: `100.0`

```console
$ ./bin/ara5998 demo
Field Atlas
{"agent": "ara5998", "name": "Field Atlas", "inputs": [98.0, 98.0, 20.0, 5.0], "result": [0.0, 0.0, 98.0, 100.0]}
$ ./bin/ara5998 calculate 98.0 98.0 20.0 5.0 1
```

![Agentes por rol](assets/grafico.svg)

## API

| Route | Description |
|---|---|
| `GET /` | Interfaz trilingüe del catálogo |
| `GET /api/health` | `{"ok":true,"agent":"ara5998","port":59980}` |
| `GET /api/demo` | Demo determinista en JSON |
| `POST /api/calculate` | `{"a":..,"b":..,"c":..,"d":..,"variant":1}` → result JSON |

## Arquitectura

Programa Crystal único: núcleo de cálculo puro, CLI y `HTTP::Server` de la stdlib ligado solo a `127.0.0.1`. La página trilingüe del catálogo (EN por defecto, PT, ES, preferencia guardada en `localStorage`) incrusta los 98 agentes con búsqueda y filtros por tema y rol; los specs fijan catálogo, demo y límites.

## Privacidad

Local y privado: sin cuenta, sin nube, sin telemetría, sin peticiones externas. Tu propiedad, cultivos, animales y notas nunca salen de esta máquina.

## Límites honestos

Herramienta educativa y local: sin cuentas, sin rastreo, nada sale de este dispositivo y no reemplaza a un agrónomo, veterinario o servicios de emergencia, no da recomendación agronómica o veterinaria personalizada y no promete rendimiento ni precio. Manejo animal, plagas, salud y emergencia son solo educativos.

## Pruebas

`make check` ejecuta `crystal tool format --check`, `crystal spec` (catálogo de 98, caso verificado a mano, búsqueda/filtros, límites educativos en los tres idiomas, página trilingüe, ejemplo de accesibilidad, READMEs enlazados, gráfico determinista), la demo, diff del gráfico y build limpio.

## Licencia

MIT © 2026 allyxzs. Parte de la familia ARA (59xx · Campo, Agricultura y Vida Rural).
