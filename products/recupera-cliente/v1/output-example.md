# Saída de Exemplo — Dados Sintéticos

## C001 — PRIORITÁRIO
**Motivo:** maior combinação disponível de recência, histórico e frequência, além de sinal explícito de interesse anterior.  
**Confiança:** ALTA.

**Mensagem inicial**
> Oi, Ana! Você tinha perguntado sobre novos horários para avaliação estética. Estou retomando o contato para saber se ainda faz sentido para você. Se quiser, posso te orientar sobre os horários disponíveis.

**Follow-up 1**
> Oi, Ana! Passando só para saber se você ainda quer verificar os horários da avaliação. Se não for o momento, tudo bem.

**Follow-up 2**
> Vou encerrar por aqui para não te incomodar. Se quiser retomar futuramente, é só chamar.

**Revisão humana:** SIM.

## C002 — BAIXA_PRIORIDADE
**Motivo:** interação relativamente recente e poucos sinais disponíveis para justificar reativação imediata.  
**Confiança:** MÉDIA.

**Mensagem inicial**
> Oi, Bruno! Tudo bem? Estou entrando em contato para saber se você gostaria de voltar a conversar sobre limpeza de pele. Se fizer sentido, posso te passar as informações disponíveis.

**Follow-ups:** revisar manualmente antes de usar.

**Revisão humana:** SIM.

## C003 — DADOS_INSUFICIENTES
**Motivo:** data da última interação ausente.  
**Confiança:** BAIXA.

**Mensagem:** DADO AUSENTE — completar a data antes de processar.

**Revisão humana:** SIM.

## C004 — DADOS_INSUFICIENTES
**Motivo:** não há autorização de canal e existe pedido explícito de não receber mensagens comerciais.

**Mensagem:** BLOQUEADA.

**Follow-ups:** nenhum.

**Revisão humana:** SIM.
