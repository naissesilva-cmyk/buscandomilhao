# Recupera Cliente v1 — Arquitetura de Entrega

## Objetivo

Entregar o produto somente a compradores autorizados, sem publicar o pacote pago em URL pública, GitHub ou página de vendas.

## Arquitetura aprovada

1. Página de vendas pública.
2. Checkout Kiwify.
3. Confirmação de pagamento.
4. Área de entrega autenticada.
5. Acesso ao pacote Recupera Cliente v1.
6. Suporte e garantia.

## Estado atual

- Produto Kiwify: ativo.
- Tipo: pagamento único digital.
- Preço: R$37.
- Garantia: 7 dias.
- Checkout: ativo.
- Página de vendas: configurada.
- Entrega protegida: PENDENTE.
- GO comercial: BLOQUEADO.

## Requisito de segurança

O pacote pago não pode ser disponibilizado por:

- URL pública sem autenticação;
- repositório público;
- GitHub Pages;
- arquivo diretamente exposto pela página de vendas;
- senha fixa compartilhada publicamente;
- link permanente sem controle de acesso.

## Estratégia

A entrega deve usar uma área autenticada. A alternativa preferencial é a área de membros da própria Kiwify, pois reduz superfície operacional e elimina a necessidade de manter autenticação, recuperação de acesso e revogação em infraestrutura própria.

Se for usada uma área externa, ela deverá possuir:

- autenticação individual;
- autorização baseada no status da compra;
- revogação após reembolso quando aplicável;
- proteção contra enumeração de usuários;
- logs de acesso sem armazenar conteúdo desnecessário;
- rate limiting;
- nenhuma credencial embutida no frontend;
- separação entre conteúdo público e conteúdo pago.

## Regra de não publicação

Até a entrega protegida estar validada, o CTA comercial pode permanecer apontando para o checkout, mas o lançamento de tráfego pago fica bloqueado.

## Critério de GO

Só liberar comercialização quando:

- compra aprovada resultar em acesso;
- comprador sem autorização não conseguir acessar;
- sessão expirada exigir nova autenticação;
- conteúdo pago não aparecer no HTML público;
- reembolso/revogação tiver procedimento definido;
- suporte souber recuperar acesso;
- teste de compra e teste negativo estiverem registrados.
