# Pagamentos

## Recebedor

### Criação de conta

POST /communities/:community_id/recipient

Payload:
```
recipient: {
      "transfer_interval": "weekly",
      "transfer_day": 5,
      "transfer_enabled": true,
      "bank_account": {
          :bank_code => '237',
          :agencia => '1935',
          :agencia_dv => '9',
          :conta => '23398',
          :conta_dv => '9',
          :type => 'conta_corrente',
          :legal_name => 'foo bar loem',
          :document_number => '111.111.111-11'
        }
    }
```
## Contas bancárias

### Criação de conta
*IMPORTANTE*: Não há opção para alteração de conta bancária

POST /communities/:community_id/bankaccount
```
bank_account: {
      :bank_code => '237',
      :agencia => '1935',
      :agencia_dv => '9',
      :conta => '23398',
      :conta_dv => '9',
      :type => 'conta_corrente',
      :legal_name => 'foo bar loem',
      :document_number => '111.111.111-11'
    }
```