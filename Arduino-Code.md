#define IR_PIN 34

#define IN1 26
#define IN2 27
#define IN3 25
#define IN4 33

#define RED_LED   21
#define GREEN_LED 22

const unsigned long RUN_TIME        = 120000;
const unsigned long COOLDOWN_TIME   = 1000;
const unsigned long FAN_START_DELAY = 2000;
const unsigned long FAN_EXTRA_TIME  = 2000;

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
  Serial.println(" System Ready!");
}

void loop() {
  unsigned long now = millis();
  int irValue = digitalRead(IR_PIN);

  bool objectDetected = (irValue == 0);

  if (cycleRunning) {
    if (objectDetected && !lastObjectDetected) {
      objectCount++;
    }
  }
  lastObjectDetected = objectDetected;

  if (!objectDetected && !cycleRunning) {
    machineTurnOFF();
  }

  if (cooldownActive) {
    if (now - cooldownStartTime >= COOLDOWN_TIME) {
      cooldownActive = false;
      Serial.println(" Cooldown finished. Ready again.");
    } else {
      delay(50);
      return;
    }
  }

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
    Serial.print(" Cycle Count = ");
    Serial.println(triggerCount);
    Serial.println("--------------------------------------------------");
  }

  if (cycleRunning) {
    unsigned long elapsed = now - cycleStartTime;

    if (!fanRunning && (now - fanStartTime >= FAN_START_DELAY)) {
      fanON();
      Serial.println(" Fan motor ON");
    }

    int remaining = (RUN_TIME - elapsed) / 1000;
    if (remaining < 0) remaining = 0;

    int currentSecond = elapsed / 1000;
    if (currentSecond != lastPrintedSecond) {
      lastPrintedSecond = currentSecond;
      Serial.print("Remaining time: ");
      Serial.print(remaining);
      Serial.println(" sec");
    }

    if (elapsed >= RUN_TIME) {
      if (wandRunning) {
        wandOFF();
        Serial.println(" Wand motor OFF (15 sec done)");
      }

      if (fanRunning && fanExtraStartTime == 0) {
        fanExtraStartTime = now;
        Serial.println("Soft Stop: Fan will run 2 sec more...");
      }

      if (fanRunning && (now - fanExtraStartTime >= FAN_EXTRA_TIME)) {
        fanOFF();
        Serial.println("Fan motor OFF (extra 2 sec done)");

        Serial.print("Total objects detected in this cycle = ");
        Serial.println(objectCount);

        Serial.print(" Total cycles completed = ");
        Serial.println(triggerCount);

        cycleRunning = false;
        fanExtraStartTime = 0;

        cooldownActive = true;
        cooldownStartTime = now;
        Serial.println(" Cooldown started...");
        Serial.println("--------------------------------------------------");
      }
    }
  }

  delay(50);
}