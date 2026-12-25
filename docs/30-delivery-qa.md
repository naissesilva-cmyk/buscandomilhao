# Recupera Cliente v1 — QA de Entrega

## Gate

Este documento valida a cadeia:

**venda → pagamento → acesso → conteúdo → suporte → revogação**

## Testes obrigatórios

| ID | Cenário | Resultado esperado |
|---|---|---|
| D-01 | visitante abre página | conteúdo comercial público somente |
| D-02 | visitante tenta acessar conteúdo pago diretamente | acesso negado |
| D-03 | comprador aprovado entra | acesso concedido |
| D-04 | comprador abre novamente | acesso permanece válido |
| D-05 | sessão expira | autenticação solicitada novamente |
| D-06 | usuário não comprador tenta acessar | acesso negado |
| D-07 | URL do conteúdo é compartilhada | não deve conceder acesso por si só |
| D-08 | dados de outro comprador são informados | nenhum acesso cruzado |
| D-09 | conteúdo contém dados sintéticos | claramente identificado como exemplo |
| D-10 | pacote contém segredo/token | teste deve falhar o release |
| D-11 | pedido reembolsado | procedimento de revogação deve ser executável |
| D-12 | comprador solicita suporte | fluxo de recuperação documentado |

## Testes negativos de segurança

Não considerar aprovado se existir:

- senha universal;
- token fixo no JavaScript público;
- arquivo pago acessível por URL previsível;
- credencial dentro do repositório;
- dados reais de clientes no pacote;
- acesso baseado apenas em e-mail sem mecanismo de autenticação confiável.

## Evidência mínima

Registrar:

- produto e preço;
- checkout;
- método de entrega;
- resultado de D-01 a D-12;
- data do teste;
- ambiente;
- responsável pela validação;
- decisão GO/NO-GO.

## Regra

Falha em qualquer teste crítico bloqueia a entrada comercial.
