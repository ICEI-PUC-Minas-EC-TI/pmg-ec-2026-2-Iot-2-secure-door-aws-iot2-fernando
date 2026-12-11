# Secure Door IoT

## Campus

Coração Eucarístico

## Curso

Engenharia da Computação

## Semestre

5º semestre

## Disciplina

IoT 2

## Integrantes

Fernando Vieira da Rocha Valentim

## Orientador

Mario Guimaraes Buratto

## Resumo

Projeto de porta com ESP32, RFID e autenticação TOTP. O firmware se comunica com o AWS IoT Core por MQTT; o aplicativo Flutter se comunica com um backend Go no AWS Lambda por HTTPS. O DynamoDB armazena cartões, dados de pareamento, proprietários e tentativas de acesso.

![ESP32](https://img.shields.io/badge/ESP32-E7352C?style=for-the-badge&logo=espressif&logoColor=white)
![C](https://img.shields.io/badge/C-A8B9CC?style=for-the-badge&logo=c&logoColor=white)
![Go](https://img.shields.io/badge/Go-00ADD8?style=for-the-badge&logo=go&logoColor=white)
![Terraform](https://img.shields.io/badge/Terraform-844FBA?style=for-the-badge&logo=terraform&logoColor=white)
![Flutter](https://img.shields.io/badge/Flutter-02569B?style=for-the-badge&logo=flutter&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-FF9900?style=for-the-badge)

```mermaid
flowchart LR
    ESP["ESP32 com cache RFID local"]
    APP["Aplicativo Flutter"]
    IOT["IoT Core"]
    LAMBDA["Lambda (backend)"]
    DB["DynamoDB (armazenamento)"]

    ESP <-->|MQTT sobre TLS| IOT
    IOT <--> LAMBDA
    LAMBDA <--> DB
    APP -->|HTTPS / Function URL| LAMBDA
```

## Código

Todo o código está em [Codigo/](Codigo/README.md), mantendo a estrutura original: [firmware ESP32](Codigo/core/), [backend Go](Codigo/backend/), [aplicativo Flutter](Codigo/app/) e [Terraform](Codigo/terraform/). As instruções e os detalhes do projeto estão neste README.

## Aplicativo

[README do aplicativo](App/README.md)

## Banco de Dados

[README do banco de dados](Banco%20de%20Dados/README.md)

## Apresentação

[README da apresentação](Apresentacao/README.md)

## Manual de Utilização

[Manual](Manual/manual%20de%20utiliza%C3%A7%C3%A3o.md)

## Documentação

- [Introdução](Documentacao/01-Introduc%C3%A3o.md)
- [Metodologias Ágeis](Documentacao/02-Metodologias%20%C3%81geis.md)
- [Desenvolvimento](Documentacao/03-Desenvolvimento.md)
- [Testes](Documentacao/04-Testes.md)
- [Conclusão](Documentacao/05-Conclus%C3%A3o.md)
- [Referências](Documentacao/06-Refer%C3%AAncias.md)

## Serviços AWS

| Serviço | Finalidade | Provisionamento |
| --- | --- | --- |
| AWS IoT Core | MQTT autenticado do ESP32, tópicos e regras de RFID e sincronização da porta | Terraform cria o Thing, certificado, política e regras de tópicos em `Codigo/terraform/aws_iot.tf` e `Codigo/terraform/aws_lambda.tf` |
| AWS Lambda | Um backend em Go para HTTPS, eventos IoT e verificações periódicas de timeout | `Codigo/terraform/aws_lambda.tf` |
| Lambda Function URL | Entrada HTTPS para o Flutter | `Codigo/terraform/aws_lambda.tf` |
| DynamoDB | Cartões, janelas de pareamento, proprietários e tentativas de acesso | `Codigo/terraform/aws_dynamodb.tf`, `Codigo/terraform/aws_door_sync.tf`, `Codigo/terraform/aws_access_attempts.tf` |
| IAM | Limita as permissões do Lambda e do ESP32; permite que o IoT invoque o Lambda | Terraform define papéis, políticas e permissões de invocação em `Codigo/terraform/aws_lambda.tf` e `Codigo/terraform/aws_iot.tf` |

## Pareamento da porta

```mermaid
sequenceDiagram
    participant ESP as ESP32
    participant App as Aplicativo Flutter
    participant Backend
    Note over ESP: Um clique inicia o pareamento
    ESP->>Backend: Registra o código via MQTT
    ESP-->>App: Usuário digita o código exibido
    App->>Backend: Código + chave pública via HTTPS
    Note over Backend: Valida o código e salva o proprietário
    Backend-->>ESP: Confirmação via MQTT
    Backend-->>App: HTTP 200
```

## Botão de depuração

| Cliques | Ação |
| --- | --- |
| 1 | Inicia o pareamento se não estiver pareado; cancela se estiver em andamento |
| 2 | Abre o servo localmente para depuração, sem autorização do backend |
| 3 | Limpa o estado de pareamento local e o cache RFID local |
| Segurar | Nenhuma ação |

## Tópicos MQTT

| Tópico | Emissor → receptor | Finalidade |
| --- | --- | --- |
| `doors/<door>/card-read` | ESP32 → Lambda | Solicitação de acesso RFID |
| `doors/<door>/decision` | Lambda → ESP32 | `grant`, `deny` ou `next` |
| `doors/<door>/sync` | ESP32 → Lambda | `start` ou `cancel` com `code`, `issued_at` e `expires_at` |
| `doors/<door>/sync-status` | Lambda → ESP32 | `accepted` com o `code` correspondente, ou `reset` |
| `doors/<door>/totp-setup` | Lambda → ESP32 | Segredo de configuração ou estado de cadastramento |
| `doors/<door>/totp-confirm` | ESP32 → Lambda | Primeiro código TOTP durante o cadastramento |
| `doors/<door>/access-response` | ESP32 → Lambda | Envio de TOTP ou cancelamento da tentativa |
| `doors/<door>/servo-opening` | ESP32 → Lambda | Comando de abertura do servo aceito |

As regras do IoT adicionam `event_type: "mqtt-iot"` e derivam `mqtt_route` de cada tópico.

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

## Rotas HTTP

Function URL (a partir da raiz do repositório): `terraform -chdir=Codigo/terraform output -raw pairing_url`

Todas as rotas usam `POST`. As solicitações exigem `issued_at` e `signature` assinados pelo proprietário, exceto `/sync/accept`, `/totp/confirm` e `/totp/verify`.

| Rota | Campos adicionais | Finalidade |
| --- | --- | --- |
| `/sync/accept` | `code`, `public_key` | Parear usando o código do OLED e uma chave P-256 SPKI em Base64 |
| `/sync/delete` | — | Remover o pareamento na nuvem e notificar a porta |
| `/totp/setup` | — | Exibir o segredo de cadastramento na porta |
| `/totp/ready` | — | Mudar a porta para a entrada de código pelo controle IR |
| `/totp/status` | — | Consultar o estado do cadastramento |
| `/totp/confirm` | `code` | Confirmar o cadastramento pela API |
| `/totp/verify` | `code` | Verificar um código sem abrir a porta |
| `/totp/revoke` | — | Remover o TOTP e restaurar a política somente RFID |
| `/access/settings/read` | — | Ler a política de acesso |
| `/access/settings/save` | `methods` | Salvar a política somente RFID ou RFID + TOTP |
| `/access/activity` | — | Ler as tentativas recentes |

## Cadastramento TOTP

1. Solicite TOTP no Flutter. Leia o QR code do OLED no Android ou use a tecla Esquerda do controle IR para entrada manual.
2. O Flutter chama `/totp/ready`. Digite o código de seis dígitos no controle IR.
3. O sexto dígito é enviado por MQTT. O Lambda confirma o cadastramento.

## Firmware

Esta cópia não inclui `Codigo/core/main/secrets.h` nem a biblioteca vendorizada `qrcodegen`. O firmware usa ambos; para compilá-lo, é necessário fornecê-los separadamente.

Configure `secrets.h` localmente com `WIFI_SSID`, `WIFI_PASSWORD`, `IOT_ENDPOINT`, `THING_NAME`, `ROOT_CA`, `DEVICE_CERT` e `PRIVATE_KEY`. Não publique credenciais ou chaves privadas. O [manual de utilização](Manual/manual%20de%20utiliza%C3%A7%C3%A3o.md) detalha a preparação e o pareamento.

A partir de `Codigo/core/`, compile com `idf.py build`, depois grave e abra o monitor serial:

```bash
idf.py -p /dev/ttyUSB0 flash monitor
```

| Comando em `door>` | Ação |
| --- | --- |
| `help` | Lista os comandos |
| `sync` | Inicia ou cancela o pareamento |
| `reset_door_sync` | Limpa o pareamento local e o cache RFID |
| `clear_cache` | Limpa somente o cache RFID local |
| `wifi_set "SSID" "password"` | Salva as credenciais Wi-Fi de 2,4 GHz e reinicia; omita a senha para uma rede aberta |
| `wifi_offline` | Desconecta o Wi-Fi por 30 segundos |

As credenciais Wi-Fi inseridas pela serial substituem `Codigo/core/main/secrets.h` e persistem após uma gravação normal do firmware ou um reset do pareamento. O monitor ecoa os comandos. Saia com **Ctrl+]**.

| Ícone no OLED | Significado |
| --- | --- |
| `P` | Pareado |
| `A` | MQTT da AWS pronto |
| `C` | Pelo menos um cartão salvo após uma autorização online somente com RFID |

O acesso offline verifica UIDs em cache apenas quando o Wi-Fi está desconectado. Não consegue verificar TOTP nem revogações posteriores na nuvem.

| Entrada IR | Cadastramento e acesso |
| --- | --- |
| Sexto dígito | Envio automático |
| `*` | Limpa os dígitos |
| `#` | Cancela a entrada do código ou a tentativa de acesso |

## Aplicativo Flutter

Execute a partir de `Codigo/app/`. Adicione `-d linux` para Linux desktop.

O Flutter não lê `.env`: para informar a URL do backend, use `--dart-define=PAIRING_URL=<function-url>`. O Terraform configura `IOT_ENDPOINT` e `THING_NAME` como variáveis de ambiente do Lambda.

| Modo | Comando |
| --- | --- |
| Demonstração em memória | `flutter run` |
| Backend real | `flutter run --release` |
| Backend personalizado | `flutter run --release --dart-define=PAIRING_URL=<function-url>` |

| Tela | Finalidade |
| --- | --- |
| Pair Device | Digitar o código do OLED |
| TOTP | Configurar e visualizar códigos que mudam periodicamente |
| Activity | Visualizar tentativas recentes e horários dos comandos do servo |
| Settings | Configurar a política de acesso ou excluir o pareamento |
| Restart demo | Reiniciar os dados da demonstração em memória |

## Protocolo de acesso

Uma tentativa online começa com RFID. O backend lê a política uma vez e retorna `grant`, `deny` ou `next`. Exemplo de payload de `decision`:

```json
{"uid":"21 B2 D6 06","request_id":"0123456789abcdef","decision":"next","method":"totp","step":2,"total":2,"timeout_seconds":30,"expires_at":1800000000}
```

| Evento | Comportamento |
| --- | --- |
| `access-response` | Mesmo ID de solicitação, etapa e método; `action: submit` inclui `code`, `action: cancel` não inclui |
| Código incorreto ou método sem suporte | Nega o acesso |
| Solicitação duplicada | Reenvia o resultado salvo sem reiniciar o prazo |
| Timeout | Até 30 segundos por etapa e dois minutos por tentativa; o Lambda verifica tentativas pendentes a cada minuto |
| `grant` final correspondente | O ESP32 solicita a abertura do servo |
| `servo-opening` | Registra `opening_commanded_at` uma vez; indica um comando do servo, não a posição física da porta |

A atividade retorna as 20 tentativas mais recentes, da mais nova para a mais antiga. Os registros de tentativas não contêm códigos digitados nem segredos. O TTL do DynamoDB cuida apenas da retenção.

## Deploy do backend e reset

Compile com `go build ./...` a partir de `Codigo/backend/`. A partir da raiz do repositório:

```bash
bash Codigo/backend/build.sh
terraform -chdir=Codigo/terraform plan
terraform -chdir=Codigo/terraform apply
```

Use o firmware correspondente; decisões antigas `yes`/`no` são incompatíveis com `grant`/`deny`/`next`.

```bash
bash Codigo/terraform/scripts/reset_door_sync.sh
```

O script de reset pede confirmação, limpa o pareamento e a atividade na nuvem, mantém os UIDs RFID salvos e envia um reset para a porta. Se a porta estava offline, use `reset_door_sync` ou três cliques para limpar seu estado local.
