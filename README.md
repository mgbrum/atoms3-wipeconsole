# AtomS3-WipeConsole

Interface Web baseada em **Web Bluetooth API (BLE UART)** para controle, monitoramento e sanitização autônoma de switches Datacom (`DM4001`, `DM4270` e `DmSwitch 2104G2`) via console serial RS-232 utilizando um **M5Stack AtomS3**.

## Acesso à Interface Web

A aplicação está publicada via HTTPS no GitHub Pages:
👉 **[https://mgbrum.github.io/atoms3-wipeconsole/](https://mgbrum.github.io/atoms3-wipeconsole/)**

> **Requisito:** Utilize o navegador **Google Chrome** (Android, Windows, macOS ou Linux) com o Bluetooth ativado. Navegadores iOS (Safari) e Firefox não suportam nativamente a Web Bluetooth API.

---

## Funcionalidades

* **Conexão BLE sem instalação:** Pareamento direto pelo navegador usando o serviço Nordic UART (`6e400001-b5a3-f393-e0a9-e50e24dcca9e`).
* **Simulação de Sanitização:** Valida o fluxo de comunicação entre o aplicativo e o microcontrolador sem alterar configurações no switch.
* **Execução de Wipe Real:** Dispara a rotina de limpeza de configuração (`erase startup-config`) com confirmação dupla de segurança.
* **Terminal Interativo:** Permite enviar comandos CLI manuais (ex: `show version`, `show running-config`) e visualizar o retorno da console em tempo real.
* **Exportação de Auditoria:** Gera e baixa um relatório `.txt` com timestamp contendo todo o log da sessão.

---

## Hardware Utilizado

* **Microcontrolador:** M5Stack AtomS3 (ESP32-S3)
* **Conversor de Nível:** Módulo TTL para RS-232 (MAX3232) conectado à porta Grove (`G1` RX / `G2` TX)
* **Interface Física:** Cabo console RJ45 conectado à porta Console do switch Datacom (`9600 bps, 8N1`)
