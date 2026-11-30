# Exercício guiado — Aula 1 (Vitrine)

Provedor usado: **Groq, `openai/gpt-oss-120b`** (free tier). Todos os prints são do modelo real, não do mock.

## Parte 1 · Trocar o provedor para o Groq
- `.env` com `AI_PROVIDER=groq` e a chave do Groq (o arquivo não é versionado).
- Critério de pronto: o badge no topo mostra `groq · openai/gpt-oss-120b`.
- Print: [`1-badge-groq-free-tier.png`](1-badge-groq-free-tier.png).
- Prompt de exemplo "Cafeteria", sem a regra do FAQ: **6 passos, 5 tool calls, 2992 tokens de saída** (log `[chat] fim: stop`).
- Não fiz o desafio de comparar com outros modelos do Groq (`gpt-oss-20b`, `qwen`).

## Parte 2 · System prompt
Regra nova em `src/lib/prompts/generation.tsx`: toda landing tem uma seção de FAQ com exatamente 4 perguntas, antes do CTA final.

| | Sem a regra | Com a regra |
|---|---|---|
| Resultado | sem FAQ | seção "Perguntas frequentes" com 4 perguntas (`/components/FAQ.jsx`) |
| Passos / tool calls | 6 / 5 | 9 / 8 |
| Tokens de saída | 2992 | 4868 |
| Print | [`2a-system-prompt-antes.png`](2a-system-prompt-antes.png) | [`2b-system-prompt-depois.png`](2b-system-prompt-depois.png) |

Uma regra a mais mudou o custo: ~63% mais tokens de saída e 3 passos extras, porque o modelo criou um arquivo novo para o FAQ. É uma única amostra de cada, sem repetição.
Duas regras que se contradizem não foram testadas.

## Parte 3 · Campo `strengths` no schema do Review
- `strengths: z.array(z.string())` em `src/lib/review/schema.ts`.
- **Ao adicionar o campo, 3 testes quebraram:** dois fixtures de `schema.test.ts` (sem `strengths`) e o teste da rota `/api/review`, porque o mock devolvia um review sem o campo. O schema é o contrato; o mock e os fixtures não o cumpriam mais.
- Correção: `mockReview` em `src/lib/mock-model.ts`, os fixtures, um teste novo do contrato e chips verdes no `ReviewPanel` (acima das issues).
- Verificação: `npm test` (242 passando), `npm run lint` (0 erros), `npm run build` e `npm run test:e2e` (2 passando, com checagem dos chips).
- Print com o modelo real: [`3-review-com-pontos-fortes.png`](3-review-com-pontos-fortes.png) (score 78, 3 pontos fortes, 6 issues, 10,7 s).

## Observação
Em Windows os scripts do `package.json` (sintaxe `VAR=valor comando`) não rodam no `cmd`; usei o Git Bash para o build e o e2e sem alterar o repositório.
