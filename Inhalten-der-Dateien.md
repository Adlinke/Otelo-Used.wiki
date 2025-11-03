# Embedded SIM-Integration mit Raspberry Pi

## Standort: Dresden, Deutschland  
## Entwicklerin: Adila Linke

Dieses Projekt dokumentiert die Integration einer GSM-SIM-Karte in ein selbst entwickeltes Raspberry-Pi-System zur sicheren Kommunikation, SMS-Verarbeitung und mobilen Datenanbindung. Die Hardware und Software wurden vollständig von Adila Linke in Dresden konzipiert und umgesetzt.

### Funktionen
- SIM800L GSM-Modul via UART
- SMS-Versand und -Empfang über AT-Befehle
- Netzregistrierung und Signalüberwachung
- Python-Schnittstelle zur Steuerung
- Geschäftskritische Nutzung der Rufnummer +49 162 4883700

### Hardware
- Eigenentwickelter Raspberry Pi
- SIM800L GSM-Modul
- 5V Stromversorgung
- UART-Verbindung über GPIO

### Software
- Python 3.x
- `pyserial` für serielle Kommunikation
- AT-Befehlsschnittstelle

### Nutzung
```bash
python3 sim_control.py
