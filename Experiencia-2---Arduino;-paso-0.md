Desarrollo:

1.- Protoboard: El protoboard es, básicamente, una placa de material conductor con una carcasa que presenta diversas perforaciones que permiten la conexión de componentes como lo son potenciómetros, leds, transistores, microprocesadores, entre otros y que, como el nombre lo indica, permite la colocación de prototipos electrónicos sobre si misma.
2.- Potencia de trabajo del led: Para el presente corresponde a la capacidad del componente (en este caso, un diodo emisor de luz LED) de convertir la energía eléctrica en trabajo, particularmente para este caso, en luz, por tanto, corresponde a la potencia consumida o "absorbida" por el elemento del circuito, cuya unidad de medida suele ser el Watt o el kiloWatt.
3.- Diagrama **Eléctrico**: Se adjuntan dos diagramas eléctricos, los cuales corresponden al circuito empleado para el programa "Blink" de arduino y el segundo que permite la comunicación serial del circuito, conociendo así el valor referencial entregado por el potenciómetro:
![Circuito con potenciómetro](https://photos.app.goo.gl/yAKfJjd8H72RzTsn6)
![Circuito sin potenciómetro](https://photos.app.goo.gl/cLzyGyfViRqE3f2X6)
4.- Los códigos se adjuntan a continuación (cabe destacar que se realizaron modificaciones a los códigos de ejemplo originales):

`/*
  Blink

  Turns an LED on for one second, then off for one second, repeatedly.

  Most Arduinos have an on-board LED you can control. On the UNO, MEGA and ZERO
  it is attached to digital pin 13, on MKR1000 on pin 6. LED_BUILTIN is set to
  the correct LED pin independent of which board is used.
  If you want to know what pin the on-board LED is connected to on your Arduino
  model, check the Technical Specs of your board at:
  https://www.arduino.cc/en/Main/Products

  modified 8 May 2014
  by Scott Fitzgerald
  modified 2 Sep 2016
  by Arturo Guadalupi
  modified 8 Sep 2016
  by Colby Newman

  This example code is in the public domain.

  http://www.arduino.cc/en/Tutorial/Blink
*/

int i=1;
// the setup function runs once when you press reset or power the board
void setup() {
  // initialize digital pin LED_BUILTIN as an output.
  pinMode(12, OUTPUT);
}

// the loop function runs over and over again forever
void loop() {

  
    for (i = 0; i <= 255; i++)
    {
      analogWrite(11,i);   // turn the LED on (HIGH is the voltage level)
      delay(10);                       // wait for a second
      analogWrite(11, 0);    // turn the LED off by making the voltage LOW
      delay(10);
    }
    for (i = 255; i >= 0; i--)
    {
      analogWrite(11,i);   // turn the LED on (HIGH is the voltage level)
      delay(10);                       // wait for a second
      analogWrite(11, 0);    // turn the LED off by making the voltage LOW
      delay(10);
    }
        
    // wait for a second
}`

`//Variable donde almacenaremos el valor del potenciometro
long valor;
 
void setup() {
  //Inicializamos la comunicación serial
  Serial.begin(9600);
  
  //Escribimos por el monitor serie mensaje de inicio
  Serial.println("Inicio de sketch - valores del potenciometro");
 
}
 
void loop() {
  // leemos del pin A0 valor
  valor = analogRead(A0);
 
  //Imprimimos por el monitor serie
  Serial.print("El valor es = ");
  Serial.println(valor);
  delay(100);
 
}`
 
