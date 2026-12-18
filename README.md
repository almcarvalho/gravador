# LC Gravador para ESP32 

Projeto da **LC Sistemas** para gravar novos programas em um ESP32 pelo celular, via Wi-Fi, sem precisar de computador nas próximas atualizações.

O gravador fica em uma partição independente, permitindo instalar programas de buzzer, relé, sensores e outros projetos sem precisar incluir código OTA em cada aplicativo.

**Compatibilidade:** ESP32 Dev Module clássico com 4 MB de flash, botão BOOT (GPIO 0), botão EN e LED no GPIO 2.

## 1. Instalação inicial pelo computador

Esta etapa é necessária apenas uma vez. Instale o Python no computador, eu to usando o 3.11.4. Utilize o arquivo **gravador.bin**, que já contém o bootloader, a tabela de partições e o portal de gravação.

### Instalar o esptool

Com o Python instalado, abra o vscode com uma pasta vazia, nela iremos trabalhar, abra o terminal nela:

```bash
python -m pip install --upgrade esptool
```

Conecte o ESP32 ao computador pelo USB, identifique a porta COM no Arduino IDE e feche o monitor serial.

Abra o terminal na pasta onde você baixou o firmware. Por exemplo, no CMD:

**Substitua COM5 pela porta COM do seu ESP32 em todos os comandos abaixo.**

### Fazer backup da memória flash (opcional, mas recomendado)

```bash
python -m esptool --chip esp32 --port COM5 read-flash 0x000000 0x400000 backup.bin
```

### Apagar a memória flash

**Atenção:** este comando apaga o programa, as configurações e os dados existentes. Execute somente depois de fazer o backup.

```bash
python -m esptool --chip esp32 --port COM5 erase-flash
```

### Gravar o firmware completo

```bash
python -m esptool --chip esp32 --port COM5 write-flash 0x0 gravador.bin
```

Aguarde a conclusão da gravação. Caso o esptool não consiga conectar automaticamente, mantenha BOOT pressionado, pressione e solte EN e solte BOOT quando a conexão for estabelecida.

## 2. Como gravar um programa pelo celular

1. Pressione e solte EN (RESET), sem segurar BOOT.
2. O LED do GPIO 2 ficará aceso por 6 segundos.
3. Durante esse período, dê um toque no botão BOOT.
4. Aguarde o LED começar a piscar.
5. Conecte o celular à rede Wi-Fi **LC-GRAVADOR-ESP32** (sem senha).
6. Abra o navegador e acesse **http://192.168.4.1**.
7. Selecione o arquivo de aplicativo `.bin` e clique em **Gravar firmware**.
8. Aguarde o reinício do ESP32.

O portal também permite configurar uma rede Wi-Fi pelo WiFiManager, de forma opcional. Não é necessário ter internet para gravar.

## 3. Status do LED

| LED (GPIO 2) | Significado |
| --- | --- |
| Aceso por até 6 segundos | Janela para acionar o modo de gravação |
| Piscando lentamente | Portal aguardando novo firmware |
| Piscando rapidamente | Gravação em andamento |
| Aceso após a gravação | Gravação concluída; reinício em seguida |

## 4. Observações

- Para as próximas atualizações, exporte apenas o binário do aplicativo (normalmente `.ino.bin`), com até 1.310.720 bytes (1,25 MiB).
- Não envie o firmware completo, `.merged.bin`, bootloader ou tabela de partições pelo portal.
- Não utilize o botão Upload do Arduino IDE após a instalação inicial: ele pode substituir o bootloader personalizado.
- O ESP32 recebe e grava código já compilado; ele não compila arquivos `.ino`.
- O portal é aberto, sem senha. Utilize em um ambiente confiável.
- Firmware compilado e validado estruturalmente; o funcionamento ainda precisa ser confirmado em uma placa física.

---

Postamos alguns reels explicativos em nosso insta de como usar esse projeto
não esquece de deixar seu feedback vlw!

**LC Sistemas — @br.lcsistemas**
