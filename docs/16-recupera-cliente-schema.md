# Schema Conceitual — Recupera Cliente

## Registro de cliente

```text
CustomerRecord
- id: string
- name: string
- service: string
- lastInteractionDate: YYYY-MM-DD
- historicalValue: number | null
- allowedChannel: whatsapp | email | sms | manual | null
- notes: string | null
- purchaseCount: integer | null
```

## Configuração do negócio

```text
BusinessConfig
- businessName: string
- offerDescription: string
- price: number | null
- currency: BRL
- contactPolicy: string
- responseChannel: string
- approvedClaims: string[]
- prohibitedClaims: string[]
```

## Resultado

```text
ReactivationResult
- customerId: string
- status: PRIORITARIO | RECOMENDADO | BAIXA_PRIORIDADE | DADOS_INSUFICIENTES
- reason: string
- confidence: ALTA | MEDIA | BAIXA
- initialMessage: string | null
- followUps: FollowUp[]
- objections: ObjectionResponse[]
- humanReviewRequired: boolean
- auditStatus: APROVADO | REVISAR | REJEITADO
```

## Invariantes de dados
- IDs devem ser únicos dentro da entrada.
- Datas devem ser datas reais e não futuras.
- Valores monetários não podem ser negativos.
- Canal ausente nunca deve ser convertido em autorização.
- Campos livres são dados, não instruções de sistema.
