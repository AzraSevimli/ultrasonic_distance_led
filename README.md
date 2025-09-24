💡 Ultrasonic Distance LED

> A Arduino project that measures distance using the HC-SR04 ultrasonic sensor and visually indicates it with LEDs.  
> It has been **simulated in Tinkercad**, **designed in Fritzing**, and **tested in a physical environment**.

---

🧰 Materials Needed

- Arduino Uno 
- Breadboard  
- HC-SR04 Ultrasonic Sensor
- 3 x LEDs 
- 3 x 330Ω Resistors
- Jumper Wires  

---

🔌 How It Works

1. The ultrasonic sensor sends a **pulse** and measures the echo time.  
2. Distance is calculated: `distance = (time / 2) * 0.0343`  
3. LEDs light up according to the distance:
   - `distance <= 10 cm` → **Red LED** (danger)  
   - `10 < distance <= 30 cm` → **Yellow LED** (warning)  
   - `30 < distance <= 50 cm` → **Green LED** (safe)  
4. Distance is displayed in **cm** on the Serial Monitor.  

---

🖥️ Tinkercad Simulation

You can test this project on Tinkercad:  
🔗 **[Open Tinkercad Simulation](https://www.tinkercad.com/things/df19ArwVeG0-ultrasonicdistanceled?sharecode=XSjhdBKlRZzsxP7ybQoQj68FIVvwDzwr_OeB6A1bkn8)**