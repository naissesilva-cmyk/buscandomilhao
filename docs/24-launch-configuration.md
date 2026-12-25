# Configuração de Lançamento — Recupera Cliente

## Estado
Produto tecnicamente especificado e pacote v1 fechado.

## Dependências externas
- plataforma de checkout;
- entrega digital;
- canal de publicação;
- domínio ou página pública, se utilizado.

## Configuração comercial pendente
- preço final;
- garantia/reembolso;
- nome comercial definitivo;
- checkout público.

Esses campos permanecem pendentes deliberadamente para evitar publicação ou cobrança sem decisão comercial explícita.

## Métricas do primeiro lote
Eventos mínimos:
- content_view;
- offer_click;
- checkout_start;
- purchase;
- delivery_access;
- activation;
- refund_request.

## Regra de lançamento
Não anunciar um checkout até que:
1. o produto esteja entregue;
2. a página descreva exatamente o que é vendido;
3. o comprador consiga executar o primeiro fluxo;
4. a política de reembolso esteja definida;
5. o link público tenha sido testado.

## Segurança
Nenhum segredo, token ou credencial deve aparecer no repositório, nos vídeos ou nos exemplos.
