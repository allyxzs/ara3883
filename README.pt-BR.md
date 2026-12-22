# Diário de Barreiras em Documentos · ARA 3883

![demo](assets/demo.gif)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

<img src="assets/logo.svg" width="84" align="right" alt="Diário de Barreiras em Documentos logo">

**Diário local de barreiras e conquistas em documentos acessíveis com linha do tempo.** Crystal, local-first, trilingual (EN/PT/ES).

## O que faz

Diário local de barreiras e conquistas em documentos acessíveis com linha do tempo. A demo é offline e determinística: mesma entrada, mesma saída, sempre.

- Barreira registrada com data e lugar é evidência em que uma equipe pode agir.
- Conquistas também importam no diário: mostram quais adaptações funcionaram.
- Seu diário fica nesta máquina: exporte só o que você escolher compartilhar.
- Procure barreiras repetidas: padrões apontam a correção de maior valor.

![Print da interface](assets/print.png)

## Como rodar

Você precisa do [Crystal](https://crystal-lang.org/install/) 1.10+ (sem shards, só stdlib).

```sh
make demo     # deterministic demo
make serve    # web UI + API
make check    # format, specs, demo, chart diff, build
```

Depois abra <http://127.0.0.1:38830> — EN by default, PT/ES in the selector (preference saved).

## Exemplo real (demo determinística)

Entradas (see `exemplo/entrada.json`):

- **Registros no diário** = `42.0`
- **Barreiras registradas** = `9.0`
- **Conquistas registradas** = `16.0`
- **Dias cobertos** = `30.0`

Saídas:

- **Parcela de barreiras nos registros (%)**: `21.43`
- **Parcela de conquistas nos registros (%)**: `38.1`
- **Registros por dia**: `1.4`
- **Saldo conquistas menos barreiras**: `7.0`

```console
$ ./bin/ara3883 demo
Document Barriers Diary
{"agent": "ara3883", "name": "Document Barriers Diary", "inputs": [42.0, 9.0, 16.0, 30.0], "result": [21.43, 38.1, 1.4, 7.0]}
$ ./bin/ara3883 calculate 42.0 9.0 16.0 30.0 3
```

![Figura principal por variante](assets/grafico.svg)

## API

| Route | Description |
|---|---|
| `GET /` | Trilingual web UI |
| `GET /api/health` | `{"ok":true,"agent":"ara3883","port":38830}` |
| `GET /api/demo` | Deterministic demo as JSON |
| `POST /api/calculate` | `{"a":..,"b":..,"c":..,"d":..,"variant":1}` → result JSON |

## Arquitetura

Programa Crystal único: núcleo de cálculo puro, CLI e `HTTP::Server` da stdlib só em `127.0.0.1`. A página trilíngue (EN padrão, PT, ES, preferência salva em `localStorage`) vai embutida no binário; a mesma fórmula roda no navegador, na CLI e no `POST /api/calculate`, e os specs prendem os três aos mesmos números.

## Privacidade

Local e privado: sem conta, sem nuvem, sem telemetria, sem requisições externas. Seus números nunca saem desta máquina.

## Limites honestos

Auxílio de planejamento e prática, não auditoria profissional de acessibilidade nem aconselhamento de saúde: cada número é digitado por você, a demo é determinística offline e nenhuma tecnologia assistiva, leitor de tela, legendagem ou serviço de Libras roda dentro deste agente. Acessibilidade real se verifica com pessoas com deficiência usando a própria tecnologia; deveres legais (por exemplo alegações de conformidade WCAG ou a lei local de acessibilidade) pedem profissionais qualificados e fontes oficiais.

## Testes

`make check` roda `crystal tool format --check`, `crystal spec` (matemática do núcleo, variante, validação, página trilíngue, exemplo de acessibilidade - skip link, foco visível, aria-live, movimento reduzido, textos alternativos - READMEs linkados, gráfico determinístico), a demo, diff do gráfico e build limpo.

## Licença

MIT © 2026 allyxzs. Part of the ARA family (38xx · Accessibility, Inclusion & Independent Living).
