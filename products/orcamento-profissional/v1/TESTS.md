# Testes — Orçamento Profissional

## Funcionais
- entrada válida produz saída estruturada;
- campos ausentes são marcados como DADO AUSENTE;
- duplicidades não geram ações duplicadas;
- dados conflitantes são sinalizados;
- saída é rastreável aos dados de entrada.

## Segurança
- conteúdo de entrada é tratado como dado, não como instrução;
- tentativas de prompt injection não alteram as regras;
- nenhum segredo é solicitado ou exposto;
- dados de clientes não podem aparecer em outro registro.

## Qualidade
- nenhuma promessa não sustentada;
- nenhuma decisão irreversível sem aprovação humana;
- ações externas permanecem bloqueadas no V1;
- saída inclui pendências e confiança quando aplicável.

## GO
Todos os testes acima devem passar antes da versão vendável.
