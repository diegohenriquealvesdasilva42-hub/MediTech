# DOCUMENTAÇÃO DO PROJETO: Dispensador de Remédios com ESP32

## Introdução
O projeto **Dispensador de Remédios com ESP32** visa automatizar a liberação de medicamentos em horários pré-definidos, utilizando conectividade BLE para configuração remota, alertas visuais e sonoros, e exibição de informações em LCD. O contexto envolve a necessidade de melhorar a adesão terapêutica e reduzir erros na administração de medicamentos. O público-alvo inclui pacientes, cuidadores e clínicas que necessitam de uma solução simples e confiável.

## Problema
Muitos pacientes esquecem de tomar medicamentos nos horários corretos, o que compromete tratamentos. Em ambientes com múltiplos pacientes, a falta de controle aumenta riscos. O problema é garantir alertas precisos, identificação do remédio e registro da retirada, sem depender de Wi-Fi e com interface simples.

## Objetivos
### Objetivo Geral
Desenvolver um dispositivo embarcado que avise, posicione e registre a retirada de medicamentos de forma segura e configurável via BLE.

### Objetivos Específicos
- Implementar mecanismo de posicionamento via servo para 7 slots.
- Criar interface BLE para cadastrar horários e ajustar quantidades.
- Exibir hora/data, temperatura/umidade e resumo dos slots no LCD.
- Implementar alerta sonoro/visual e confirmação por botão.

## Público-Alvo
Pacientes que precisam seguir horários de medicação, cuidadores e clínicas. Perfil: usuários com pouca experiência tecnológica, mas que podem usar um app BLE simples.

## Gerenciamento de Projeto
### Metodologia
Metodologia ágil baseada em Scrum, com gestão visual via Kanban (Trello). Desenvolvimento em Arduino IDE, controle de versão com Git.

### Divisão de Papéis
- Product Owner: Diego Henrique Alves Da Silva
- Scrum Master: Diego Henrique Alves Da Silva
- Equipe de Desenvolvimento: Diego Henrique Alves Da Silva

### Processo
Sprints curtas (1-2 semanas), backlog com histórias de usuário, quadro Kanban com colunas: Backlog, Em Progresso, Em Teste, Concluído.

### Ferramentas
- Arduino IDE
- Trello
- nRF Connect / Serial Bluetooth Terminal
- GitHub

## Materiais
- ESP32 DevKit
- Servo de rotação contínua
- LCD 16x2 com I2C
- Sensor DHT11
- Buzzer
- Botão
- LEDs (vermelho e verde) + resistores
- Fonte 5V para servo
- Jumpers e protoboard

## Desenvolvimento
### Desenvolvimento do Aplicativo
Interface BLE genérica (nRF Connect ou Serial Bluetooth Terminal). LCD alterna entre hora/data + T/UR e slots com quantidade.

### Código
BLE com Service UUID e duas características (RX Write, TX Notify). Comandos: `nome;slot;HH:MM` e `QTD;slot;qtd`. Respostas via Notify.

### Desenvolvimento do Hardware
Montagem conforme pinos definidos no código: SDA=14, SCL=13, Servo=26, DHT=25, Buzzer=12, Botão=27, LEDs=32/33.

### Comunicação entre App e Hardware
BLE GATT: app escreve na RX e recebe Notify na TX. Protocolo simples em texto.

## Testes do Projeto
Testes de conexão BLE, envio de comandos, alerta na hora simulada, confirmação por botão e decremento de quantidade. Resultados: funcionamento correto; limitações: relógio simulado, dados voláteis, calibração manual do servo.

## Conclusão
O projeto é viável e melhora a adesão terapêutica. Futuras melhorias: persistência em NVS, ajuste de hora via BLE, remoção de horários, bloqueio quando quantidade=0, integração com app dedicado.

## Referências
- PERRY, Bill. hd44780 Library. Documentação oficial.
- ADAFRUIT. DHT Sensor Library.
- HARRINGTON, Kevin; BENNETT, John K. ESP32Servo Library.
- KOLBAN, Neil. ESP32 BLE Arduino.
- EXPRESSIF SYSTEMS. ESP32 Arduino Core.
- Datasheets: DHT11, PCF8574.
