## Potentielles Modell: Beschreibungsbauer

### Trainingsdaten

Kontinuierliche Raumbeschreibungen von vorhandenen MUDs (long desc., inkl. Ausgaenge) und die Himmelsrichtung in die gegangen wurde. 

Beispiel: 

     [
       ('Du stehst in einem Wald. Ausgaenge: Westen und Sueden','Norden'), 
       ('Du stehst auf einer Lichtung in einem Wald. Ausgaenge: Osten','Westen'),
     ]

### Eingabe

Raumbeschreibung (long desc.)
Gehrichtung

### Ausgabe

Beschreibung

### Unterliegendes Modell

Potentiell: seq2seq, memory networks, QRNN

### Trainingprozess

Erst kurze Raumbeschreibungen, dann immer laenger werdende Raumbeschreibungen.