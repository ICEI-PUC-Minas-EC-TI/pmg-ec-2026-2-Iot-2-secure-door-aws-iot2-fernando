# Introdução

O Secure Door IoT é um projeto de controle de acesso a uma porta com ESP32, leitor RFID, servo, visor OLED, controle infravermelho, aplicativo Flutter e serviços AWS. O ESP32 se comunica com o AWS IoT Core por MQTT; o aplicativo se comunica com o backend Go no AWS Lambda por HTTPS. O DynamoDB armazena cartões, pareamentos, proprietários e tentativas de acesso.

## Problema

O projeto trata da autorização de acesso à porta por cartão RFID e, quando configurado, por um segundo passo TOTP. A decisão online é feita pelo backend; o firmware possui um cache local de UIDs para acesso offline quando o Wi-Fi está desconectado.

## Objetivos

- Parear a porta com o aplicativo usando o código exibido no OLED e a chave pública do proprietário.
- Consultar o estado do cartão e aplicar uma política de acesso somente RFID ou RFID seguida de TOTP.
- Exibir as tentativas recentes e o horário dos comandos de abertura no aplicativo.

## Público-alvo

Proprietário que pareia a porta pelo aplicativo e configura sua política de acesso; pessoas que apresentam cartões RFID para solicitar acesso.

Mais detalhes sobre o funcionamento estão no [README principal](../README.md).
