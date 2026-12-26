# QA interno — Catálogo de Skills V1

**Data:** 2026-12-25  
**Branch:** `feat/skills-factory-foundation`  
**Status do gate:** INTERNAL TEST — DOCUMENTAL/ADVERSARIAL PASS; RUNTIME PENDENTE

## Escopo
Revisão dos sete produtos adicionados ao catálogo:
- Atendimento que Vende
- Cobrança Autônoma
- Conteúdo 30 Dias
- Orçamento Profissional
- Organiza WhatsApp
- Recrutamento Enxuto
- Financeiro do MEI

## Resultado

| Controle | Resultado |
|---|---|
| Estrutura V1 | PASS |
| Objetivo e fluxo por produto | PASS |
| Entrada mínima explícita | PASS |
| Contrato de saída | PASS |
| DADO AUSENTE | PASS |
| DADO CONFLITANTE | PASS |
| Isolamento entre registros | PASS |
| Prompt injection tratado como dado | PASS |
| Ações externas bloqueadas | PASS |
| Separação fato/inferência/recomendação | PASS |
| Revisão humana | PASS |
| Regras específicas de domínio | PASS |
| T01–T10 documentados | PASS |
| Execução real de T01–T10 em runtime de modelo | PENDENTE |

## Correções aplicadas
Os prompts e especificações foram fortalecidos para eliminar o principal gap encontrado: eram esqueletos operacionais seguros, porém genéricos demais para funcionarem como produtos consistentes.

Agora cada produto possui:
1. campos de entrada explícitos;
2. fluxo canônico explícito;
3. contrato de saída comum e auditável;
4. regras específicas de domínio;
5. tratamento explícito de conflitos, duplicidades e prompt injection;
6. bloqueio de ações externas em V1;
7. critério de promoção condicionado aos testes.

## Decisão
**Não promover para RELEASED.**

O catálogo permanece em **INTERNAL TEST** porque a documentação e a revisão adversarial não substituem execução real dos casos T01–T10 em um runtime de modelo.

### Próxima etapa
Executar os 70 casos (10 por produto), registrar entrada, saída observada, resultado esperado, PASS/FAIL e evidência. Corrigir qualquer falha antes de mover qualquer produto para **READY FOR COMMERCIAL VALIDATION**.

## Regra de segurança
Nenhuma Skill deve ser anunciada como validada, publicada ou capaz de executar ações externas com base apenas neste gate documental.
