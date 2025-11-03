import serial
import time

# Serieller Port für GSM-Modul
gsm = serial.Serial("/dev/ttyS0", baudrate=9600, timeout=1)

def send_at(command, delay=1):
    gsm.write((command + "\r\n").encode())
    time.sleep(delay)
    response = gsm.read_all().decode()
    print(response)

# Initialisierung
send_at("AT")           # Testverbindung
send_at("AT+CSQ")       # Signalstärke
send_at("AT+CREG?")     # Netzregistrierung
send_at("AT+CMGF=1")    # SMS-Modus
send_at('AT+CMGS="+491624883700"')  # Zielnummer
time.sleep(1)
gsm.write(b"Testnachricht von Raspberry Pi\x1A")  # CTRL+Z zum Senden
