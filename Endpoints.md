# Comunidade

 | |
-------|------------------------------------
Titulo | Atualização de dados de recebedor
URL | /communities/:id
Método | PUT
Parâmetros | **Exemplo**: 
```
{
  "community": {
    "recipient": {
      "transfer_interval": "monthly",
      "transfer_day": 15,
      "transfer_enabled": true,
      "bank_account": {
        "bank_code": 237,
        "agency": 1935,
        "agency_dig": 9,
        "account": 23398,
        "account_dig": 9,
        "type": "conta_corrente",
        "legal_name": "API BANK ACCOUNT",
        "document_number": 26268738888
      }
    }
  }
}
```