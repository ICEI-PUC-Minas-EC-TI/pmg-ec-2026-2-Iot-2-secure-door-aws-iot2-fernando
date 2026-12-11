# Conclusão

O projeto reúne firmware ESP32, aplicativo Flutter e backend Go com AWS IoT Core, Lambda e DynamoDB para pareamento e controle de acesso por RFID, com TOTP opcional na política de acesso. O aplicativo apresenta a atividade registrada e o horário do comando do servo.

O registro de `servo-opening` não confirma a posição física da porta. Uma medição dessa posição exigiria um sensor; o acesso offline também não verifica TOTP nem revogações posteriores na nuvem.
