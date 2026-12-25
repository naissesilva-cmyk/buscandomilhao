# Contratos dos Agentes — Recupera Cliente

## Arquitetura

O fluxo é sequencial e determinístico por contrato:

`InputValidator → Classifier → Prioritizer → MessageWriter → FollowUpPlanner → ObjectionHandler → QualityAuditor → Formatter`

Nenhum agente posterior pode alterar fatos da entrada. Cada etapa recebe somente o contexto mínimo necessário.

## 1. InputValidator
**Entrada:** registros brutos + configurações do negócio.  
**Saída:** registros normalizados, inválidos e avisos.  
**Pode:** validar datas, campos, canal e duplicidades.  
**Não pode:** inventar dados ou inferir fatos ausentes.

## 2. Classifier
**Entrada:** registros normalizados.  
**Saída:** status de elegibilidade e sinais objetivos.  
**Pode:** interpretar os campos fornecidos.  
**Não pode:** criar histórico, intenção ou motivo de abandono.

## 3. Prioritizer
**Entrada:** sinais objetivos + regras de negócio.  
**Saída:** fila ordenada + justificativa + confiança.  
**Regra:** ausência de sinal reduz confiança; nunca deve virar falsa precisão.

## 4. MessageWriter
**Entrada:** registro + prioridade + fatos permitidos.  
**Saída:** mensagem inicial.  
**Regra:** texto curto, natural e baseado somente nos fatos disponíveis.

## 5. FollowUpPlanner
**Entrada:** mensagem inicial + política de contato.  
**Saída:** até três contatos planejados.  
**Regra:** resposta do cliente encerra a sequência.

## 6. ObjectionHandler
**Entrada:** objeção + dados comerciais fornecidos.  
**Saída:** resposta segura ou pedido de informação faltante.  
**Regra:** nunca inventar preço, condição, prazo ou disponibilidade.

## 7. QualityAuditor
**Entrada:** saída completa.  
**Saída:** aprovado, rejeitado ou requer revisão.  
**Verifica:** fatos, segurança, duplicidade, tom, autorização e consistência.

## 8. Formatter
**Entrada:** resultado aprovado.  
**Saída:** pacote final reutilizável pelo comprador.

## Regra de isolamento
O contexto de cada negócio é um namespace lógico. Um processamento não pode reutilizar dados de outro processamento, mesmo que nomes ou empresas sejam semelhantes.
