# LabVIEW Modbus Client Library

Einfache Modbus TCP/RTU Client-Implementierung für industrielle Kommunikation.

## Version
- LabVIEW 2017 (17.0)

## Funktionen

- Modbus TCP Unterstützung
- Modbus RTU Unterstützung
- Lesen von Coils, Discrete Inputs, Holding Registers, Input Registers
- Schreiben von Coils und Holding Registers
- Einfache VI-Schnittstelle

## Unterstützte Funktionscodes

### Lese-Funktionen
- **FC 01**: Read Coils
- **FC 02**: Read Discrete Inputs
- **FC 03**: Read Holding Registers
- **FC 04**: Read Input Registers

### Schreib-Funktionen
- **FC 05**: Write Single Coil
- **FC 06**: Write Single Register
- **FC 15**: Write Multiple Coils
- **FC 16**: Write Multiple Registers

## VIs

### Modbus_Init.vi
Initialisiert die Modbus-Verbindung

**Eingänge:**
- IP-Adresse (TCP) oder COM-Port (RTU)
- Port-Nummer (Standard: 502)
- Slave-ID (1-247)
- Timeout (ms)

**Ausgänge:**
- Connection Handle
- Error

### Modbus_Read.vi
Liest Daten vom Modbus-Server

**Eingänge:**
- Connection Handle
- Funktionscode
- Start-Adresse
- Anzahl

**Ausgänge:**
- Daten (Array)
- Error

### Modbus_Write.vi
Schreibt Daten zum Modbus-Server

**Eingänge:**
- Connection Handle
- Funktionscode
- Start-Adresse
- Daten (Array)

**Ausgänge:**
- Error

## Verwendung

### TCP Beispiel

```
1. Modbus_Init.vi aufrufen
   - IP: "192.168.1.100"
   - Port: 502
   - Slave ID: 1

2. Modbus_Read.vi aufrufen
   - FC: 3 (Read Holding Registers)
   - Adresse: 0
   - Anzahl: 10

3. Verbindung schließen
```

### RTU Beispiel

```
1. Modbus_Init.vi aufrufen
   - Port: "COM1"
   - Baudrate: 9600
   - Slave ID: 1

2. Modbus_Write.vi aufrufen
   - FC: 6 (Write Single Register)
   - Adresse: 100
   - Wert: 1234
```

## Konfiguration

### Modbus TCP
- Standard-Port: 502
- IP-Adresse des Servers erforderlich
- Keine serielle Konfiguration nötig

### Modbus RTU
- Baudrate: 9600, 19200, 38400, 57600, 115200
- Datenbits: 8
- Parität: None, Even, Odd
- Stoppbits: 1, 2

## Anwendungen

- SPS-Kommunikation
- Sensor-Abfrage
- Aktorsteuerung
- SCADA-Systeme
- Energiezähler auslesen
- Gebäudeautomation

## Protokoll-Details

### Modbus TCP Frame
```
[MBAP Header (7 Bytes)] + [PDU (max 253 Bytes)]
- Transaction ID (2 Bytes)
- Protocol ID (2 Bytes, immer 0)
- Length (2 Bytes)
- Unit ID (1 Byte)
- Function Code (1 Byte)
- Data (N Bytes)
```

### Modbus RTU Frame
```
[Slave ID] + [Function Code] + [Data] + [CRC16]
```

## Fehlerbehandlung

Alle VIs geben Error-Cluster zurück:
- **Error 1**: Verbindungsfehler
- **Error 2**: Timeout
- **Error 3**: Ungültiger Funktionscode
- **Error 4**: Ungültige Adresse
- **Error 5**: CRC-Fehler (RTU)

## Systemanforderungen

- LabVIEW 2017 oder höher
- Windows 7/8/10
- NI-VISA für RTU (serielle Kommunikation)
- Netzwerkzugang für TCP

## Einschränkungen

- Keine Modbus ASCII Unterstützung
- Maximal 125 Register pro Lesevorgang
- Maximal 2000 Coils pro Lesevorgang
- Keine Broadcast-Unterstützung

## Performance

- TCP: ~10-50ms pro Anfrage
- RTU: ~50-200ms pro Anfrage (abhängig von Baudrate)

## Troubleshooting

- **Keine Verbindung**: IP/Port prüfen, Firewall checken
- **Timeout**: Slave-ID korrekt? Server erreichbar?
- **Ungültige Daten**: Byte-Order prüfen (Big/Little Endian)
- **RTU Fehler**: Baudrate, Parität, Verkabelung prüfen

## Erweiterungen

- Automatische Reconnect
- Mehrere Verbindungen gleichzeitig
- Modbus ASCII Support
- Error-Logging
- Diagnose-Tools
