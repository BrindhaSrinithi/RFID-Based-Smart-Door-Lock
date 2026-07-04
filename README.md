# RFID-Based-Smart-Door-Lock
## PROJECT DESCRIPTION:
This project implements a smart door locking system using an EM18 RFID reader and a 125 kHz RFID card. When an authorized RFID card is scanned, the Arduino verifies the card's unique ID and activates a relay to power the solenoid lock, allowing the door to unlock for a few seconds. Unauthorized cards are denied access, and a buzzer and LED provide visual and audible feedback. This project demonstrates secure access control using RFID authentication.

## COMPONENETS REQUIRED:
1. Arduino Uno
2. EM18 RFID Reader (125 kHz)
3. 125 kHz RFID Cards/Tags
4. 12V Solenoid Lock
5. 1-Channel Relay Module (5V)
6. 12V DC Adapter
7. Buzzer
8. Green LED
9. Red LED
10. 220Ω Resistors (2)
11. Breadboard
12. Jumper Wires
## WORKING PRINCIPLE:
- EM18 continuously scans for RFID cards.
- User places an RFID card near the reader.
- Arduino reads the card's unique ID.
- If the card is authorized:
    - Green LED turns ON.
    - Relay is activated.
    - Solenoid lock unlocks for 5 seconds.
    - Buzzer gives a short beep.
- If the card is unauthorized:
   - Red LED turns ON.
   - Buzzer sounds for 2 seconds.
   - Door remains locked.
## FEATURES:
- RFID-based authentication
- Secure door locking mechanism
- Access granted and access denied indication
- Automatic door locking after a delay
- Simple and low-cost implementation
- Beginner-friendly Arduino project
## APPLICATIONS:
- Smart Home Door Lock
- Office Access Control
- Hostel Room Security
- Laboratory Entry System
- Smart Locker
- Cabinet SecuritY
  
