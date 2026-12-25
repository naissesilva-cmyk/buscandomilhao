# SF-013 — Configuração comercial real

## Estado

**NO-GO para divulgação e venda pública.**

O produto já foi criado na Kiwify para evitar divergência entre a página e o checkout, mas o fluxo de entrega protegida ainda não está conectado.

## Identificadores

- Produto: Recupera Cliente v1
- Kiwify product_id: `3b3cd830-009f-11f2-86bb-9d0ea3d65bf3`
- Checkout Kiwify: `https://pay.kiwify.com.br/bFxoXzh`
- Preço: R$37,00
- Tipo: pagamento único / digital
- Garantia configurada: 7 dias
- Página de vendas: `https://recupera-cliente-fjvuhi4po-sistemas-e9d2.vercel.app`

## Estado da página

A página está publicada como preview comercial, mas está deliberadamente com:

- `noindex,nofollow`;
- CTA sem redirecionamento para pagamento;
- aviso explícito de que o fluxo comercial está em preparação.

Isso impede que a página seja tratada como campanha ativa antes do fechamento da entrega.

## Gate de publicação

Só mudar a página para venda ativa quando todos forem verdadeiros:

1. pacote final do produto fechado;
2. mecanismo de entrega protegido configurado;
3. compra de teste concluída sem expor o conteúdo;
4. acesso do comprador validado;
5. reembolso/garantia documentados;
6. página apontando para o checkout real;
7. checkout apontando para a página de obrigado/entrega correta;
8. teste negativo de acesso sem compra;
9. teste de revogação após reembolso/cancelamento;
10. GO comercial registrado.

## Regra

A existência do checkout não significa que o produto está pronto para venda. **Sem entrega protegida, o produto permanece NO-GO.**
