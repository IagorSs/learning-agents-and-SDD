# notas-api

Esqueleto inicial de uma API de notas, usando Node.js, TypeScript e Zod. A API ainda não implementa rotas, persistência ou regras de negócio; o projeto está preparado para receber essas funcionalidades.

## Requisitos

- Node.js 24.x
- npm

## Instalação

Na raiz do projeto, instale as dependências:

```sh
npm install
```

## Executar em desenvolvimento

```sh
npm run dev
```

Esse comando executa `src/index.ts` usando `tsx`. Por enquanto, o arquivo é apenas um placeholder: não inicia um servidor HTTP e o processo termina sem expor endpoints.

## Scripts disponíveis

| Comando | Descrição |
| --- | --- |
| `npm run dev` | Executa o ponto de entrada TypeScript com `tsx`. |
| `npm test` | Executa testes Node.js com `tsx` em arquivos `src/**/*.test.ts`. Ainda não há testes no projeto. |
| `npm run typecheck` | Verifica os tipos TypeScript sem gerar arquivos em `dist/`. |

## Tecnologias

- **Zod** para validação de dados.
- **TypeScript** em modo estrito, com módulos `NodeNext` e alvo ES2022.
- **tsx** para executar TypeScript durante o desenvolvimento e nos testes.
- **@types/node** para os tipos da API do Node.js 24.

## Estrutura atual

```text
.
├── src/
│   └── index.ts
├── .gitignore
├── package.json
├── package-lock.json
├── README.md
└── tsconfig.json
```

O diretório `dist/` é o destino configurado para a saída compilada e está ignorado pelo Git.
