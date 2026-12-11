## Tabelas DynamoDB

| Tabela | Chave | Conteúdo |
| --- | --- | --- |
| `secure-door-01-allowed-cards` | `RFID_UID` | UIDs de cartões com `status`: `active` ou `revoked`; apenas `active` concede acesso |
| `secure-door-01-door-sync` | `door` | `code`, `status` (`pending`, `cancelled`, `accepted`), `issued_at`, `expires_at` (TTL) |
| `secure-door-01-owners` | `door` | Chave pública do proprietário, cadastramento TOTP e política de acesso |
| `secure-door-01-access-attempts` | `door`, `request_id` | Cópia da política, resultado e horário do comando de abertura; TTL de sete dias |

Cartões de teste atuais:

- `21 B2 D6 06` — ativo
- `89 9A 8B 06` — revogado

Os nomes usam o prefixo `<thing_name>` configurado. Após o deploy, adicione o cartão inicial:

```bash
aws dynamodb put-item --region us-east-1 \
  --table-name secure-door-01-allowed-cards \
  --item '{"RFID_UID":{"S":"21 B2 D6 06"},"status":{"S":"active"}}'
```

As definições das tabelas estão em [`Codigo/terraform/`](../Codigo/terraform/) e o acesso aos dados em [`Codigo/backend/`](../Codigo/backend/).
