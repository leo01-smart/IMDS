# GPIO - BSRR-Validierung
## 1. Testinformationen
- Projekt: IMDS v0.1 - Bring-Up
- Test-ID: GPIO-BSRR-001
- Datum: 06.12.2026
- Board: NUCLEO-G474RE
- Referenz: RM0440, Abschnitt 9.4.7
## 2. Testziel
Funktionale Validierung des Setzens und Zurücksetzens
von PA5 über das BSRR-Register.
## 3. Implementierung
```c
GPIOA->BSRR = (1U << 5);
HAL_Delay(500);
GPIOA->BSRR = (1U << 21);
HAL_Delay(500);
```
## 4. Messergebnisse
| Messpunkt | ODR-Sollwert | ODR-Istwert | Ergebnis |
|---|---|---|---|
| Vor Setzen | 0x00000000 | 0x00000000 | OK |
| Nach Setzen | 0x00000020 | 0x00000020 | OK |
| Vor Rücksetzen | 0x00000020 | 0x00000020 | OK |
| Nach Rücksetzen | 0x00000000 | 0x00000000 | OK |
## 5. Fazit
Alle Registerwerte entsprechen den Sollwerten.
PA5 wird erfolgreich über BSRR gesetzt und zurückgesetzt.
Die nominelle Blinkfrequenz beträgt 1 Hz.
Zeitverhalten und konkurrierende Interruptzugriffe
wurden nicht messtechnisch validiert.
**Testergebnis: BESTANDEN**
