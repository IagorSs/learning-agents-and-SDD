# Memória do projeto

## Stack técnica
- Node.js 24 (`engines: ^24`) e TypeScript 7.1, modo estrito, ES2022/NodeNext.
- Zod 4 valida dados nas fronteiras externas.
- HTTP usa `node:http` de propósito; não adicionar framework HTTP.

## Como testar
- Testes usam `node:test` com `tsx`; arquivos `src/**/*.test.ts`.

## Comandos
- `npm run dev` — entrypoint da API, alvo `localhost:3000` (atualmente placeholder).
- `npm run cli` — executa a CLI.
- `npm test` — roda os testes.
- `npm run typecheck` — verifica os tipos sem emitir arquivos.

## Estrutura
- `src/domain`: tipos e schemas Zod; sem I/O.
- `src/store`: persistência in-memory atrás de interface.
- `src/service`: regras de negócio.
- `src/http`: interface HTTP sobre `node:http`.
- `src/cli.ts`: interface de linha de comando.
- `specs/`: especificações e artefatos spec-driven.
- Camadas não pulam: `http`/`cli` → `service` → `store`.

## Convenções
- Validar com Zod toda entrada externa.
- Erros de domínio são classes e são traduzidos na borda (`http`/`cli`).
- Lógica nova nasce com teste; `npm test` e `npm run typecheck` devem ficar verdes.
- Nunca commitar secrets nem ler `.env`.

## Fluxo de trabalho
- `/especificar` → planejar → `/tarefas` → `/implementar`.
- Exigir revisão humana entre cada fase; guardar artefatos em `specs/`.
