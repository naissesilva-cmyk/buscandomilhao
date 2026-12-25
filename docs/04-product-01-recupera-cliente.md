# Produto 01 — Skill Recupera Cliente

## Problema

Pequenos negócios possuem clientes antigos, mas não sabem quem priorizar nem o que escrever para tentar reativá-los.

## Resultado desejado

Transformar uma lista de clientes em uma fila priorizada de reativação, com mensagens personalizadas e sequência de follow-up.

## Entradas

- nome;
- serviço/produto;
- data da última compra;
- valor histórico, quando disponível;
- canal permitido;
- observações comerciais opcionais.

## Saídas

- segmentação;
- prioridade;
- motivo da priorização;
- mensagem inicial;
- follow-ups;
- tratamento de objeções;
- status de acompanhamento;
- relatório resumido.

## Agentes

1. Classificador de clientes.
2. Estrategista de reativação.
3. Redator de mensagens.
4. Tratador de objeções.
5. Organizador de follow-up.
6. Auditor de qualidade.

## Limites

Não inventar histórico, desconto, disponibilidade, depoimentos ou resultados. Não enviar mensagens automaticamente sem mecanismo de aprovação quando o canal exigir ação humana.

## MVP

Versão inicial deve funcionar com dados fornecidos pelo comprador, sem depender de integração proprietária. O objetivo é validar disposição a pagar antes de desenvolver integrações.
