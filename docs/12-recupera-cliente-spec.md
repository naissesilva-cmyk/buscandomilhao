# Especificação Operacional — Skill Recupera Cliente

## 1. Objetivo
Transformar uma lista de clientes inativos em uma fila priorizada de reativação, com mensagens personalizadas e sequência de follow-up, sem inventar fatos.

## 2. Entrada mínima
Cada registro deve conter:
- nome;
- produto/serviço;
- data da última compra/atendimento;
- valor histórico ou faixa de valor;
- canal permitido.

Campos opcionais:
- observações fornecidas pelo usuário;
- quantidade de compras;
- motivo conhecido de inatividade;
- preferência de contato.

## 3. Validação
Rejeitar ou marcar como incompleto quando:
- faltar nome ou identificador suficiente;
- não houver data de última compra/atendimento;
- o canal não estiver autorizado;
- dados contraditórios impedirem priorização.

Nunca preencher lacunas com suposição.

## 4. Classificação
A Skill deve gerar:
- status: `PRIORITÁRIO`, `RECOMENDADO`, `BAIXA PRIORIDADE`, `DADOS INSUFICIENTES`;
- motivo objetivo;
- próxima ação;
- nível de confiança.

A priorização deve considerar recência, valor histórico, frequência quando disponível e sinais explícitos fornecidos pelo usuário. Não atribuir score clínico, financeiro ou sensível.

## 5. Mensagem
Para cada cliente elegível:
1. abertura curta;
2. referência somente a fatos presentes na entrada;
3. proposta de retorno sem promessa enganosa;
4. CTA simples;
5. alternativa de não receber novas mensagens quando aplicável.

## 6. Follow-up
Máximo inicial: 3 contatos planejados.
- T0: primeira mensagem.
- T+3 a T+5 dias: lembrete contextual.
- T+7 a T+10 dias: encerramento educado.

Se houver resposta, interromper a sequência automática e transferir para atendimento humano.

## 7. Objeções
A Skill deve responder a objeções com base apenas em informações fornecidas pelo negócio. Exemplos:
- "Agora não": resposta curta + porta aberta.
- "Quanto custa?": usar preço fornecido; se ausente, pedir que o usuário preencha.
- "Não tenho interesse": respeitar e não insistir.
- "Como vocês conseguiram meu contato?": orientar resposta transparente baseada na origem real informada.

## 8. Saída
A saída padrão deve conter:
- resumo da base;
- fila priorizada;
- mensagens;
- follow-ups;
- respostas a objeções;
- campos que precisam de preenchimento humano;
- checklist antes do envio;
- relatório final em formato reutilizável.

## 9. Invariantes
- Nunca inventar histórico, desconto, preço, disponibilidade, depoimento ou resultado.
- Nunca enviar automaticamente sem autorização explícita do usuário e mecanismo compatível com o canal.
- Nunca ocultar incerteza.
- Nunca usar um cliente para gerar contexto de outro.
- Dados de um negócio não podem aparecer em outro negócio.

## 10. Limites
A Skill não substitui CRM, jurídico, contabilidade ou atendimento humano. Integrações com WhatsApp/CRM ficam fora do MVP até haver demanda comprovada.

## 11. Definição de pronto
O produto está funcional quando um usuário consegue fornecer uma base válida e obter uma fila de ação + mensagens utilizáveis, repetindo o fluxo sem intervenção secreta do criador.
