# Arquitetura da Fábrica

## Camadas

1. Pesquisa: captura e priorização de problemas.
2. Produto: especificação, agentes, prompts, templates e testes.
3. Conteúdo: roteiros, narração, cenas, edição, thumbnails e Shorts.
4. Distribuição: YouTube, redes sociais e mídia paga quando economicamente justificável.
5. Conversão: landing page, checkout, garantia e entrega.
6. Dados: eventos, métricas, feedback e aprendizado.

## Fluxo

Problema → especificação → Skill → testes → embalagem → demonstração → conteúdo → tráfego → venda → feedback → versão seguinte.

## Separação

Produto, conteúdo e dados devem ser desacoplados para permitir trocar ferramentas sem reescrever a lógica comercial.

## Segurança

Segredos nunca entram no Git. Dados de clientes devem ser minimizados. Casos de teste usam dados sintéticos. Acesso a ferramentas segue menor privilégio. Nenhuma automação de produção é considerada segura sem evidência verificável.
