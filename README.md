
PODE ACONTECER DE ACHAR ? SIM MAS AS CHANCES NORMAIS SAO:
Puzzle 12: demorou 5 segundos e na segunda tentativa 7 segundos .
Puzzle 20: leva em média perto de 1 hora. Como a busca é sorteada, pode sair em poucos minutos ou demorar algumas horas.
consegui resolver em 15 minutos.

Com 67 chaves/s, o range do puzzle 71 tem cerca de 1,18 x 10²¹ chaves possíveis (2^70).

Tempo médio esperado até encontrar: cerca de 560 bilhões de anos — mais de 40 vezes a idade do universo.

Chance de encontrar em prazos reais:

Em 1 ano ligado: cerca de 1 em 560 bilhões
Em 10 anos: cerca de 1 em 56 bilhões
Em 100 anos: cerca de 1 em 5,6 bilhões

COMO INSTALAR O PROGAMA NO SEU ESP32 LILYGO
VIDEO ENSINANDO 
https://youtu.be/JCzVKw3GLI4

OU SIGA O PASSO A PASSO ABAIXO
1. Instalar o Arduino IDE

em arduino.cc/en/software


2. Adicionar suporte ao ESP32 no Arduino IDE
Abra o Arduino IDE → File > Preferences (ou Arduino IDE > Settings no Mac).
No campo "Additional Boards Manager URLs", cole:
https://raw.githubusercontent.com/espressif/arduino-esp32/gh-pages/package_esp32_index.json

Clique OK.

Vá em Tools > Board > Boards Manager, procure por "Espressif Systems" E BAIXE O esp32 e clique Install. Isso baixa o "core" do ESP32 — pode demorar alguns minutos.

3. Instalar a biblioteca TFT_eSPI
Sketch > Include Library > Manage Libraries...
Procure por "Bodmer" O ARQUIVO É O TFT_eSPI e clique Install.


4. Configurar a TFT_eSPI para o T-Display-S3

Isso é o passo mais importante — sem ele a tela fica em branco.

Ache a pasta onde a biblioteca foi instalada:

Windows: Documentos\Arduino\libraries\TFT_eSPI
Mac: ~/Documents/Arduino/libraries/TFT_eSPI
Linux: ~/Arduino/libraries/TFT_eSPI

Abra o arquivo User_Setup_Select.h em um editor de texto.
Procure a linha:

#include <User_Setup.h>

e coloque // na frente para comentá-la:

FICANDO ASSIM 

//#include <User_Setup.h>

Procure a linha (geralmente já existe, só comentada):

//#include <User_Setups/Setup206_LilyGo_T_Display_S3.h>

e remova o // para ativá-la:

FICANDO ASSIM 
cpp
#include <User_Setups/Setup206_LilyGo_T_Display_S3.h>
Salve o arquivo.



5. Abrir o sketch
Descompacte o btc_puzzle_hunter.zip que te mandei.
Abra o arquivo btc_puzzle_hunter.ino (dê duplo-clique nele) — o Arduino IDE abre a pasta inteira, e você vai ver os outros arquivos .h como abas ao lado.


6. Selecionar a placa e a porta

Conecte o T-Display-S3 no computador via cabo USB-C.

Tools > Board > esp32 > ESP32S3 Dev Module (se aparecer "LilyGo T-Display-S3" na lista, pode usar essa opção direto, que já vem com os presets certos).
Tools > Port: escolha a porta serial que apareceu quando você plugou a placa (ex: COM5 no Windows, /dev/cu.usbmodem... no Mac, /dev/ttyACM0 no Linux).

Compilar e gravar
Clique no botão de seta (→) no canto superior esquerdo, ou Sketch > Upload.
Aguarde compilar (pode demorar 1–2 minutos na primeira vez) e gravar.

ME APOIE COM UM CAFÉ!

BTC:bc1pcdv9elrj3h4r37tkjywtndlt7n80erjxw2mmxtmsqtdq8fnj9reqf20d8r
USDB:spark1pgss880ks7ndwn6n7dyr5gr3tn4u9efc6nr2ajuswc2e70y0kw6cdffey4242r

LIGHTNING>
<img width="782" height="782" alt="Screenshot_2026-12-21-09-06-12-497_com livingroomofsatoshi wallet" src="https://github.com/user-attachments/assets/e1cc756a-50bd-4a08-b101-f0d2450aa98e" />

