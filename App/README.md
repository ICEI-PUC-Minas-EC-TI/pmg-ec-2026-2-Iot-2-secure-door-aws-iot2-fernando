## Aplicativo Flutter

Execute a partir de `Codigo/app/`. Adicione `-d linux` para Linux desktop.

O aplicativo não lê `.env`. Para usar outra URL do backend, passe `PAIRING_URL` com `--dart-define`, conforme abaixo.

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

O código está em [`Codigo/app/`](../Codigo/app/).
