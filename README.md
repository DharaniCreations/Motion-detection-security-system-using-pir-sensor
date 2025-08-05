# 🚨 IoT Motion Detector with NodeMCU and Blynk

A simple and effective motion detection system using a **PIR sensor**, **NodeMCU (ESP8266)**, and the **Blynk IoT app**. When motion is detected, an alert is sent to your smartphone via the Blynk app, and LEDs or buzzers can be activated locally. This project provides real-time security alerts using Wi-Fi and is great for home automation or basic surveillance.

---

## 📦 Components Required

| Component               | Quantity |
|-------------------------|----------|
| NodeMCU ESP8266         | 1        |
| PIR Motion Sensor (HC-SR501) | 1    |
| LED (Red and Green)     | 2        |
| 220Ω Resistors          | 2        |
| Buzzer (Optional)       | 1        |
| Jumper Wires            | As needed|
| Breadboard              | 1        |
| Smartphone with Blynk App | 1      |
| Micro USB Cable         | 1        |
| Wi-Fi Access Point      | 1        |

---

## ⚙️ How It Works

1. **PIR sensor** detects motion using infrared signals.
2. When motion is detected:
   - Red LED turns on.
   - Notification is sent to your smartphone via **Blynk App**.
   - (Optional) Buzzer sounds.
3. When idle (no motion), green LED remains ON.

---

## 🔌 Circuit Diagram

### Connections:

#### PIR Sensor:
- VCC → 3.3V (NodeMCU)
- GND → GND
- OUT → D1 (GPIO5)

#### LEDs:
- Red LED (+) → D7 (GPIO13) via 220Ω resistor
- Green LED (+) → D6 (GPIO12) via 220Ω resistor
- Both LED (–) legs → GND

#### Buzzer (optional):
- (+) → D5 (GPIO14)
- (–) → GND

---

## 📱 Blynk Setup

1. Download **Blynk IoT app** (iOS/Android)
2. Create a new project:
   - Device: NodeMCU or ESP8266
   - Connection Type: Wi-Fi
   - You’ll get an **Auth Token** by email
3. Add a **Notification widget** to your project.
4. Note your **Auth Token**, **Wi-Fi SSID**, and **Password**.

---

## 💻 Arduino Code

Make sure to install the **Blynk** and **ESP8266** board libraries.

```cpp
#define BLYNK_TEMPLATE_ID "YourTemplateID"
#define BLYNK_DEVICE_NAME "Motion Detector"
#define BLYNK_AUTH_TOKEN "YourAuthToken"

#include <ESP8266WiFi.h>
#include <BlynkSimpleEsp8266.h>

char auth[] = "YourAuthToken";
char ssid[] = "YourWiFiSSID";
char pass[] = "YourWiFiPassword";

#define pirPin D1
#define redLED D7
#define greenLED D6

void setup() {
  Serial.begin(9600);
  Blynk.begin(auth, ssid, pass);
  
  pinMode(pirPin, INPUT);
  pinMode(redLED, OUTPUT);
  pinMode(greenLED, OUTPUT);

  digitalWrite(greenLED, HIGH); // Green LED ON by default
  digitalWrite(redLED, LOW);
}

void loop() {
  Blynk.run();

  int motion = digitalRead(pirPin);
  
  if (motion == HIGH) {
    Serial.println("Motion detected!");
    digitalWrite(redLED, HIGH);
    digitalWrite(greenLED, LOW);
    Blynk.logEvent("motion_alert", "⚠️ Motion Detected!");
    delay(2000); // Prevent spamming notifications
  } else {
    digitalWrite(redLED, LOW);
    digitalWrite(greenLED, HIGH);
  }
}
