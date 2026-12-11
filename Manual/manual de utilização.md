# Manual de utilização

O [README principal](../README.md) reúne os comandos e o protocolo completo. Todo o código está em [`Codigo/`](../Codigo/).

## Preparação do firmware

1. Configure localmente `Codigo/core/main/secrets.h` com `WIFI_SSID`, `WIFI_PASSWORD`, `IOT_ENDPOINT`, `THING_NAME`, `ROOT_CA`, `DEVICE_CERT` e `PRIVATE_KEY`. O endpoint e o nome da porta devem corresponder aos recursos AWS configurados; a CA, o certificado do dispositivo e a chave privada são usados na conexão MQTT com TLS. Este arquivo não foi incluído no repositório: **não publique credenciais, certificados ou chaves privadas**.
2. A biblioteca `qrcodegen`, exigida por `Codigo/core/main/CMakeLists.txt` para exibir o QR code no OLED, também não foi incluída nesta cópia. É necessário fornecê-la separadamente antes de compilar o firmware.
3. Em `Codigo/core/`, execute `idf.py build` e depois `idf.py -p /dev/ttyUSB0 flash monitor`, ajustando a porta serial para a utilizada pelo ESP32.

Também é possível configurar a rede Wi-Fi de 2,4 GHz pelo monitor serial com `wifi_set "SSID" "password"`; para rede aberta, omita a senha. As credenciais salvas pela serial substituem as de `secrets.h` e sobrevivem a uma gravação normal do firmware ou ao reset do pareamento. Saia do monitor com **Ctrl+]**.

## Infraestrutura e aplicativo

O Terraform em `Codigo/terraform/` define os recursos AWS e configura as variáveis `IOT_ENDPOINT` e `THING_NAME` no Lambda. A partir da raiz do repositório:

```bash
bash Codigo/backend/build.sh
terraform -chdir=Codigo/terraform plan
terraform -chdir=Codigo/terraform apply
terraform -chdir=Codigo/terraform output -raw pairing_url
```

Execute o Flutter a partir de `Codigo/app/`:

| Modo | Comando |
| --- | --- |
| Demonstração em memória | `flutter run` |
| Backend real | `flutter run --release` |
| URL do backend informada explicitamente | `flutter run --release --dart-define=PAIRING_URL=<function-url>` |

Adicione `-d linux` para Linux desktop. **O aplicativo não lê `.env`**: `PAIRING_URL` é lida via `String.fromEnvironment` em `Codigo/app/lib/door_api.dart`. Se a URL do Lambda for diferente da URL padrão no código, passe-a pelo `--dart-define`; não é necessário copiar nem publicar um arquivo `.env`.

## Pareamento e acesso

1. Quando a porta não estiver pareada, pressione o botão uma vez para iniciar o pareamento. O código aparece no OLED.
2. Na tela **Pair Device** do aplicativo, digite o código exibido. O aplicativo envia o código e a chave pública ao backend; a confirmação chega à porta por MQTT.
3. Com o pareamento ativo, apresente um cartão RFID. No acesso online, o backend verifica o cartão e a política de acesso. Quando TOTP for exigido, digite os seis números no controle IR; o sexto número envia o código automaticamente.
4. Para cadastrar TOTP, solicite a configuração no aplicativo. No Android, leia o QR code do OLED; a tecla Esquerda do controle IR mostra o segredo para entrada manual. Em seguida, siga a entrada do código de seis dígitos indicada pelo aplicativo.

| Ação | Resultado |
| --- | --- |
| Um clique no botão durante o pareamento | Cancela o pareamento |
| Dois cliques | Abre o servo localmente para depuração, **sem aprovação do backend** |
| Três cliques | Limpa o pareamento local e o cache RFID local |
| `*` no controle IR | Limpa os dígitos digitados |
| `#` no controle IR | Cancela a entrada do código ou a tentativa de acesso |

No prompt serial `door>`, `help` lista os comandos; `sync` inicia ou cancela o pareamento; `reset_door_sync` limpa o pareamento e o cache RFID locais; `clear_cache` limpa somente o cache; `wifi_offline` desconecta o Wi-Fi por 30 segundos. O acesso offline usa apenas UIDs em cache quando o Wi-Fi está desconectado; não verifica TOTP nem revogações posteriores na nuvem.

## Reiniciar o pareamento para uma demonstração

O reset local por três cliques **não limpa os registros na nuvem**. Para limpar o pareamento e a atividade na nuvem, preservando os UIDs RFID salvos, execute a partir da raiz:

```bash
bash Codigo/terraform/scripts/reset_door_sync.sh
```

O script pede confirmação e envia um reset à porta. Se ela estiver offline, execute também `reset_door_sync` pela serial ou use três cliques para limpar o estado local.
