#include <SoftwareSerial.h>

SoftwareSerial sim800(10, 11); // RX, TX

void setup() {
  Serial.begin(9600);
  sim800.begin(9600);
  delay(1000);

  // Check SIM status
  sim800.println("AT");
  delay(1000);

  // Check signal quality
  sim800.println("AT+CSQ");
  delay(1000);

  // Check network registration
  sim800.println("AT+CREG?");
  delay(1000);

  // Send SMS
  sim800.println("AT+CMGF=1"); // Text mode
  delay(1000);
  sim800.println("AT+CMGS=\"+491624883700\"");
  delay(1000);
  sim800.print("Testnachricht von Embedded SIM");
  sim800.write(26); // CTRL+Z to send
}

void loop() {
  // Nothing here
}
