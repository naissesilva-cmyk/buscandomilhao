# Checkout e Entrega — Recupera Cliente

## Decisão
A primeira venda será de pagamento único. A infraestrutura de checkout deve ser simples e separada da Skill.

## Fluxo
Conteúdo → página de oferta → checkout → confirmação de pagamento → entrega → onboarding → feedback.

## Checkout
Campos mínimos:
- nome;
- e-mail;
- dados obrigatórios definidos pela plataforma de pagamento.

Não solicitar senha, token, credencial de WhatsApp ou acesso a contas externas.

## Entrega
A entrega deve conter:
1. arquivo da Skill;
2. prompt;
3. modelos de entrada;
4. exemplos;
5. Quickstart;
6. checklist;
7. versão/changelog.

## Idempotência
Uma compra deve gerar uma única entrega lógica. Reenvio deve ser seguro e não criar múltiplos acessos ou cobranças.

## Suporte
Primeira camada:
- instalação;
- preenchimento dos dados;
- interpretação da saída.

Fora do escopo:
- execução de campanhas pelo comprador;
- gestão do WhatsApp do comprador;
- consultoria comercial individual ilimitada.

## Observação de infraestrutura
A conta Kiwify atualmente possui um produto ativo chamado "WhatsApp que Vende — Versa Co.". O Recupera Cliente ainda não deve ser criado automaticamente para evitar criação duplicada ou configuração comercial sem confirmação final do preço/oferta.
