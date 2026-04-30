# CONTROLADOR-DE-TEMPERATURA-EM-DOIS-SENSORES-DE-FORMA-INDIVIDUAL
#include <Wire.h>
#include <LiquidCrystal_I2C.h>

// Endereço padrão 0x27 (verifique se o seu é 0x3F caso não ligue) [4, 5]
LiquidCrystal_I2C lcd(0x27, 16, 2);

const int buttonPin = 8;
const int potPin1 = A0;
const int potPin2 = A1;

// Variáveis de Controle
int sensorAtivo = 0;        // 0 = Sensor 1, 1 = Sensor 2
bool ultimoEstadoBotao = LOW; 

void setup() {
  lcd.init();
  lcd.backlight();
  pinMode(buttonPin, INPUT); // Certifique-se do resistor de pull-down externo [6, 7]
  
  lcd.setCursor(0, 0);
  lcd.print("Bem Vindo");
  delay(1500);
  lcd.clear();
}

void loop() {
  // 1. Lógica de Alternância (Toggle) corrigida [1, 3]
  bool estadoBotao = digitalRead(buttonPin);

  // Detecta apenas o momento em que o botão é pressionado (borda de subida) [8]
  if (estadoBotao == HIGH && ultimoEstadoBotao == LOW) {
    
    // CORREÇÃO: Inverte o valor (se era 0 vira 1, se era 1 vira 0)
    if (sensorAtivo == 0) {
      sensorAtivo = 1;
    } else {
      sensorAtivo = 0;
    }

    lcd.clear(); // Limpa a tela apenas na troca para evitar "flicker" [9]
    delay(100);  // Debounce para evitar que o ruído conte como dois cliques [10, 11]
  }
  ultimoEstadoBotao = estadoBotao; // Salva o estado para a próxima comparação

  // 2. Leitura dos sensores (ADC 10 bits: 0 a 1023) [12, 13]
  int valor1 = analogRead(potPin1);
  int valor2 = analogRead(potPin2);

  // Escalonamento para temperatura (0-50 C) conforme o roteiro [7, 14]
  int temp1 = map(valor1, 0, 1023, 0, 50);
  int temp2 = map(valor2, 0, 1023, 0, 50);

  // 3. Exibição baseada no estado ativo [1, 15]
  lcd.setCursor(0, 0);
  if (sensorAtivo == 0) {
    lcd.print("SENSOR 1 "); // Nomes sugestivos para simular ambiente real
    lcd.setCursor(0, 1);
    lcd.print("Temp: ");
    lcd.print(temp1);
  } else {
    lcd.print("SENSOR 2 ");
    lcd.setCursor(0, 1);
    lcd.print("Temp: ");
    lcd.print(temp2);
  }
  
  lcd.write(0xDF); // Símbolo de grau industrial [7]
  lcd.print("C  "); // Espaços extras limpam resíduos de números anteriores [9]
  
  delay(50); // Estabilidade da atualização do display
}
