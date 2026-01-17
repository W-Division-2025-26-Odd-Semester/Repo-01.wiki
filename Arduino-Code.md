/**
 * Automated Wand & Fan Control System
 * Hardware: ESP32, L298N Motor Driver, IR Sensor
 */

#define IR_PIN 34

// Motor Driver Pins
#define IN1 26
#define IN2 27
#define IN3 25
#define IN4 33

// Status LEDs
#define RED_LED   21
#define GREEN_LED 22

// Timing Constants (Milliseconds)
const unsigned long RUN_TIME        = 120000; // 120 seconds
const unsigned long COOLDOWN_TIME   = 1000;   // 1 second
const unsigned long FAN_START_DELAY = 2000;   // Delay before fan starts
const unsigned long FAN_EXTRA_TIME  = 2000;   // Extra cooling time

// State Variables
bool cycleRunning = false;
bool wandRunning  = false;
bool fanRunning   = false;

unsigned long cycleStartTime = 0;
unsigned long cooldownStartTime = 0;
bool cooldownActive = false;

unsigned long fanStartTime = 0;
unsigned long fanExtraStartTime = 0;

int triggerCount = 0;
int objectCount  = 0;
int lastPrintedSecond = -1;

bool offMessagePrinted = true;
bool lastObjectDetected = false;

/**
 * MOTOR CONTROLS
 */
void wandON() {
    digitalWrite(IN1, LOW);
    digitalWrite(IN2, HIGH);
    wandRunning = true;
}

void wandOFF() {
    digitalWrite(IN1, HIGH);
    digitalWrite(IN2, HIGH);
    wandRunning = false;
}

void fanON() {
    digitalWrite(IN3, LOW);
    digitalWrite(IN4, HIGH);
    fanRunning = true;
}

void fanOFF() {
    digitalWrite(IN3, HIGH);
    digitalWrite(IN4, HIGH);
    fanRunning = false;
}

/**
 * UI FEEDBACK
 */
void setMachineON_LED() {
    digitalWrite(RED_LED, LOW);
    digitalWrite(GREEN_LED, HIGH);
}

void setMachineOFF_LED() {
    digitalWrite(RED_LED, HIGH);
    digitalWrite(GREEN_LED, LOW);
}

void machineTurnOFF() {
    wandOFF();
    fanOFF();
    setMachineOFF_LED();

    if (!offMessagePrinted) {
        Serial.println("Object not detected");
        Serial.println("Machine turned OFF");
        offMessagePrinted = true;
    }
}

void setup() {
    Serial.begin(115200);
    pinMode(IR_PIN, INPUT);
    pinMode(IN1, OUTPUT);
    pinMode(IN2, OUTPUT);
    pinMode(IN3, OUTPUT);
    pinMode(IN4, OUTPUT);
    pinMode(RED_LED, OUTPUT);
    pinMode(GREEN_LED, OUTPUT);

    machineTurnOFF();
    Serial.println("System Ready!");
}

void loop() {
    unsigned long now = millis();
    int irValue = digitalRead(IR_PIN);
    bool objectDetected = (irValue == 0); // Active LOW

    // Track objects passing during a cycle
    if (cycleRunning) {
        if (objectDetected && !lastObjectDetected) {
            objectCount++;
        }
    }
    lastObjectDetected = objectDetected;

    if (!objectDetected && !cycleRunning) {
        machineTurnOFF();
    }

    // Cooldown Logic
    if (cooldownActive) {
        if (now - cooldownStartTime >= COOLDOWN_TIME) {
            cooldownActive = false;
            Serial.println("Cooldown finished. Ready again.");
        } else {
            delay(50);
            return;
        }
    }

    // Start New Cycle
    if (!cycleRunning && objectDetected) {
        cycleRunning = true;
        cycleStartTime = now;
        triggerCount++;
        objectCount = 0;
        lastPrintedSecond = -1;
        offMessagePrinted = false;

        wandON();
        setMachineON_LED();
        fanStartTime = now;

        Serial.println("Object detected");
        Serial.println("Machine turned ON");
        Serial.print("Cycle Count = ");
        Serial.println(triggerCount);
        Serial.println("--------------------------------------------------");
    }

    // Active Cycle Operations
    if (cycleRunning) {
        unsigned long elapsed = now - cycleStartTime;

        // Delayed Fan Power-Up
        if (!fanRunning && (now - fanStartTime >= FAN_START_DELAY)) {
            fanON();
            Serial.println("Fan motor ON");
        }

        // Serial Telemetry
        int remaining = (RUN_TIME - elapsed) / 1000;
        if (remaining < 0) remaining = 0;

        int currentSecond = elapsed / 1000;
        if (currentSecond != lastPrintedSecond) {
            lastPrintedSecond = currentSecond;
            Serial.print("Remaining time: ");
            Serial.print(remaining);
            Serial.println(" sec");
        }

        // Completion and Soft Stop
        if (elapsed >= RUN_TIME) {
            if (wandRunning) {
                wandOFF();
                Serial.println("Wand motor OFF");
            }

            if (fanRunning && fanExtraStartTime == 0) {
                fanExtraStartTime = now;
                Serial.println("Soft Stop: Fan running 2 sec extra...");
            }

            if (fanRunning && (now - fanExtraStartTime >= FAN_EXTRA_TIME)) {
                fanOFF();
                Serial.println("Fan motor OFF");

                Serial.print("Objects in cycle: ");
                Serial.println(objectCount);
                Serial.print("Total cycles: ");
                Serial.println(triggerCount);

                cycleRunning = false;
                fanExtraStartTime = 0;
                cooldownActive = true;
                cooldownStartTime = now;
                Serial.println("Cooldown started...");
                Serial.println("--------------------------------------------------");
            }
        }
    }

    delay(50);
}