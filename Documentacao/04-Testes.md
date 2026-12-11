# Testes do projeto

O [README principal](../README.md) registra dois cartões de teste: `21 B2 D6 06` como ativo e `89 9A 8B 06` como revogado. O aplicativo oferece uma demonstração com dados em memória, e dois cliques no botão abrem o servo localmente para depuração sem aprovação do backend.

Não há registro neste repositório de procedimentos executados, medições ou resultados de testes. Esses resultados devem ser adicionados quando estiverem disponíveis.

## Limitações descritas no projeto

- O acesso offline usa somente UIDs em cache quando o Wi-Fi está desconectado; não verifica TOTP nem revogações posteriores na nuvem.
- `servo-opening` registra um comando de abertura, não a posição física da porta.
- Nesta cópia, `secrets.h` e a biblioteca `qrcodegen` não foram incluídos; ambos são necessários para compilar o firmware.
