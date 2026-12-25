# SF-014 — Arquitetura de entrega protegida

## Objetivo

Entregar o pacote Recupera Cliente somente para compradores autorizados, sem publicar os arquivos pagos em repositório público ou em URL estática.

## Decisão arquitetural

Não usar:

- link público para ZIP;
- GitHub como hospedagem do conteúdo pago;
- arquivo pago dentro do HTML da página;
- senha compartilhada em página pública;
- conteúdo integral exposto no JavaScript do site.

## Fluxo-alvo

`Kiwify pagamento aprovado → identificação do comprador → concessão de acesso → área privada/entrega protegida → download do pacote → suporte/garantia`

## Opção preferencial

Usar uma área de membros privada da Kiwify para o produto, com o pacote e instruções dentro dela.

Motivo:

- autenticação e acesso ficam vinculados à compra;
- não expõe o pacote no site público;
- reduz código próprio;
- facilita revogação;
- reduz superfície de ataque.

## Dependência atual

A conexão de uma nova área de membros/produto do tipo "club" não está disponível pela ferramenta de automação atual. Não devemos improvisar com a área de outro produto.

## Alternativa técnica caso a área privada da Kiwify seja criada

1. criar área privada exclusiva do Recupera Cliente;
2. criar curso/módulo de onboarding;
3. disponibilizar o pacote final;
4. publicar somente depois do conteúdo completo;
5. vincular a oferta ao produto correto;
6. testar matrícula automática;
7. testar acesso sem compra;
8. testar revogação;
9. só então liberar o checkout na página.

## Critério de segurança

O comprador deve conseguir acessar o produto; uma pessoa sem compra válida não deve conseguir obter o pacote apenas conhecendo a URL pública da página.

## GO/NO-GO

**Atual: NO-GO.**

O produto e a página estão prontos para a próxima etapa, mas a entrega ainda é a dependência crítica.
