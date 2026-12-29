# Field Atlas · ARA 5998

![demo](assets/demo.gif)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

[![CI](https://github.com/allyxzs/ara5998/actions/workflows/ci.yml/badge.svg)](https://github.com/allyxzs/ara5998/actions/workflows/ci.yml)

<img src="assets/logo.svg" width="84" align="right" alt="Field Atlas logo">

**Catálogo trilíngue dos 98 agents da família ARA 59xx Campo, Agricultura & Vida Rural, com busca e filtros por tema e papel.** Crystal, local-first, trilingual (EN/PT/ES).

## O que faz

Catálogo trilíngue dos 98 agents da família ARA 59xx Campo, Agricultura & Vida Rural, com busca e filtros por tema e papel. A demo é offline e determinística: mesma entrada, mesma saída, sempre.

- Busca por número, nome, tema ou papel em qualquer um dos três idiomas; filtros combinam com a busca.
- 98 agents ara5900–ara5997 mais este hub, em 20 temas e 5 papéis (Planejador, Organizador, Cronista, Guia, Curador).
- Tudo fica neste aparelho: nada sobre sua propriedade, animais, clientes ou você é enviado a lugar nenhum.

![Screenshot](assets/print.png)

## Como rodar

Você precisa de [Crystal](https://crystal-lang.org/install/) 1.10+ (sem shards, só stdlib).

```sh
make demo     # deterministic demo
make serve    # web UI + API
make check    # format, specs, demo, chart diff, build
```

Depois abra <http://127.0.0.1:59980> — EN por padrão, PT/ES no seletor (preferência salva).

## Exemplo real (demo determinística)

Entradas (veja `exemplo/entrada.json`):

- **Agents no catálogo** = `98.0`
- **Agents catalogados com nomes reais** = `98.0`
- **Agents revisados por passada** = `20.0`
- **Passadas de revisão planejadas** = `5.0`

Saídas:

- **Agents ainda aguardando publicação**: `0.0`
- **Necessário por passada**: `0.0`
- **Projeção de catalogados**: `98.0`
- **Parcela catalogada (%)**: `100.0`

```console
$ ./bin/ara5998 demo
Field Atlas
{"agent": "ara5998", "name": "Field Atlas", "inputs": [98.0, 98.0, 20.0, 5.0], "result": [0.0, 0.0, 98.0, 100.0]}
$ ./bin/ara5998 calculate 98.0 98.0 20.0 5.0 1
```

![Agents por papel](assets/grafico.svg)

## API

| Route | Description |
|---|---|
| `GET /` | Interface trilíngue do catálogo |
| `GET /api/health` | `{"ok":true,"agent":"ara5998","port":59980}` |
| `GET /api/demo` | Demo determinística em JSON |
| `POST /api/calculate` | `{"a":..,"b":..,"c":..,"d":..,"variant":1}` → result JSON |

## Arquitetura

Programa Crystal único: núcleo de cálculo puro, CLI e `HTTP::Server` da stdlib ligado só em `127.0.0.1`. A página trilíngue do catálogo (EN padrão, PT, ES, preferência salva em `localStorage`) embute os 98 agents com busca e filtros por tema e papel; os specs prendem catálogo, demo e limites.

## Privacidade

Local e privado: sem conta, sem nuvem, sem telemetria, sem requisições externas. Sua propriedade, culturas, animais e notas nunca saem desta máquina.

## Limites honestos

Ferramenta educativa e local: sem contas, sem rastreamento, nada sai deste aparelho e não substitui agrônomo, veterinário ou serviços de emergência, não dá recomendação agronômica ou veterinária personalizada e não promete produtividade nem preço. Manejo animal, pragas, saúde e emergência são só educativos.

## Testes

`make check` roda `crystal tool format --check`, `crystal spec` (catálogo de 98, caso conferido à mão, busca/filtros, limites educativos nos três idiomas, página trilíngue, exemplo de acessibilidade, READMEs ligados, gráfico determinístico), a demo, diff do gráfico e build limpo.

## Licença

MIT © 2026 allyxzs. Parte da família ARA (59xx · Campo, Agricultura & Vida Rural).
