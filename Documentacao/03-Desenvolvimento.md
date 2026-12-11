# Desenvolvimento

## Componentes presentes no projeto

O firmware contém drivers para botão, controle infravermelho, OLED, RFID, LED RGB, servo e Wi-Fi/MQTT. O código não documenta aqui a montagem física nem o esquema de ligações.

## Firmware

O ESP32 inicia o hardware e a rede em `Codigo/core/main/main.c`. O controlador recebe eventos e coordena o pareamento, os prazos das tentativas, a entrada do controle IR e o retorno no visor. Um clique no botão inicia ou cancela o pareamento; três cliques limpam o estado local. O acesso online começa pelo RFID; o backend pode solicitar TOTP como próximo passo. Quando a autorização final corresponde à tentativa ativa, o ESP32 comanda o servo.

## Backend e armazenamento

O backend em Go recebe solicitações HTTPS do aplicativo e eventos MQTT encaminhados pelo AWS IoT Core. As tabelas DynamoDB armazenam os cartões permitidos, as janelas de pareamento, os proprietários com suas políticas de acesso e as tentativas. Terraform define os recursos AWS. Consulte as [tabelas documentadas](../Banco%20de%20Dados/README.md).

## Aplicativo

O aplicativo Flutter tem telas de pareamento, TOTP, atividade e configurações. O pareamento envia o código do OLED e uma chave pública; as solicitações do proprietário usam assinatura. O aplicativo pode consultar tentativas recentes, configurar a política de acesso e excluir o pareamento. Em modo de demonstração, usa dados em memória; em modo release, usa o backend.

## Comunicação

O ESP32 usa MQTT sobre TLS com o AWS IoT Core, que encaminha eventos ao Lambda. O aplicativo usa HTTPS pela Function URL do Lambda. As decisões `grant`, `deny` e `next` retornam à porta por MQTT. O [README principal](../README.md) lista os tópicos e as rotas.
