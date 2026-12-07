# Indi-Duino
Indi-Duino: uma alternativa para Sphero indi com Arduino Nano.

## Descrição
Este projeto consiste em um robô baseado em Arduino Nano, que utiliza um sensor de cores TCS34725 para interpretar cartões coloridos e mover-se conforme a cor detectada. O robô usa motores servo 360 e pode iniciar, parar, virar à direita ou à esquerda conforme os cartões.

## Trabalho Descritivo do Processo de Criação (TCC - UFMS)
https://repositorio.ufms.br/handle/123456789/12544

## Especificações do Hardware

### Conexões:

#### Sensor de Cores (TCS34725) - Arduino Nano
- **VIn** → 5V
- **GND** → GND
- **SCL** → A5
- **SDA** → A4
- **LED** → d5 (pwm)
- **LED2** → d6 (pwm)

#### Servos - Arduino Nano
- **Servo1** → d2
- **Servo2** → d3

### Componentes Utilizados:
- **Arduino Nano**
- **Sensor de Cores Adafruit TCS34725**
- **Servos MG90S 360**
- **Cartões coloridos para controle do movimento**
- **Bateria 9 V**

## Dependências
Antes de carregar o código no Arduino, instale as bibliotecas necessárias:

```cpp
"Adafruit_TCS34725.h"
```

A biblioteca pode ser adicionada diretamente pela Arduino IDE 2.0 ou baixada do repositório oficial:
[Adafruit TCS34725 GitHub](https://github.com/adafruit/Adafruit_TCS34725)

Também são utilizadas as bibliotecas `Wire.h` e `Servo.h`, já incluídas no ambiente padrão da Arduino IDE.

## Funcionamento
O robô interpreta as cores detectadas pelo sensor e executa comandos específicos:
- **Verde** → Inicia o percurso: aguarda 3 segundos e começa a se mover para frente
- **Azul** → Vira à direita por 1 segundo e volta a se mover para frente
- **Vermelho** → Para os motores e encerra o percurso
- **Roxo/Rosa** → Vira à esquerda por 1 segundo e volta a se mover para frente
- **Amarelo** → Executa a comemoração por 5 segundos e para os motores

O percurso começa com o cartão verde. Cada ação só é executada uma vez enquanto a mesma cor continua detectada pelo sensor. Ao detectar uma cor diferente, o robô aguarda a próxima cor válida e pode executar o próximo comando.

Os tempos das curvas e as velocidades dos dois motores podem ser ajustados nas constantes `T_ESQ`, `T_DIR`, `VELOCIDADE_L` e `VELOCIDADE_R`.

É totalmente possível cadastrar mais cores. Para isso, adicione os valores RGB calibrados em `verificaCor()`, uma nova variável de cor semelhante às existentes e uma nova condição no `loop()`.

## Calibração e ajustes

Os motores podem ser calibrados separadamente pelas constantes `VELOCIDADE_L` e `VELOCIDADE_R`. Os tempos padrão das curvas estão definidos em `T_ESQ` e `T_DIR`, ambos com 1000 ms.

O código mede a tensão da alimentação pelo ADC interno e usa esse valor para:
- compensar a velocidade dos servos conforme a carga da bateria;
- ajustar dinamicamente a intensidade dos dois LEDs de iluminação conforme a variação da tensão da bateria.

## Regulação da intensidade dos LEDs pela voltagem

O Arduino mede a tensão de alimentação em milivolts a cada leitura do loop e ajusta o brilho dos LEDs ligado aos pinos D5 e D6 por PWM. A intensidade é aumentada inversamente à queda de tensão: quando a bateria descarrega, os LEDs recebem um sinal PWM maior para manter a iluminação do sensor mais estável.

As leituras são limitadas pelos valores mínimo e máximo configurados no código, evitando brilho excessivo ou insuficiente. Os limites são definidos pelas constantes `LED_INTEGRATED_BRIGHTNESS_*` para o LED integrado e `LED_DEDICATED_BRIGHTNESS_*` para o LED dedicado.

Para a tensão inicial, o ajuste é feito uma vez no `setup()`. Depois, o brilho é recalculado continuamente no `loop()`, permitindo que a iluminação acompanhe as variações da bateria durante o funcionamento dos motores.

O serial é inicializado a 9600 baud. Os valores RGB detectados, a tensão em milivolts e as ações executadas podem ser acompanhados no Monitor Serial da Arduino IDE.



