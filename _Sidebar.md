/*
 * Small-Scale Organic Waste Composting Machine - Controller Firmware
 * Capacity: ~5-6 kg per batch
 *
 * Libraries: OneWire, DallasTemperature, LiquidCrystal_I2C
 */

#include <OneWire.h>
#include <DallasTemperature.h>
#include <LiquidCrystal_I2C.h>

// ---------------- Pin map ----------------
#define PIN_TEMP      2   // DS18B20 data (4.7k pull-up to 5V)
#define PIN_HEATER    4   // Relay/SSR for heater (active HIGH)
#define PIN_FAN       5   // Relay/MOSFET for exhaust fan
#define PIN_MOTOR_PWM 6   // Motor driver PWM (speed)
#define PIN_MOTOR_DIR 7   // Motor driver direction
#define PIN_BTN_START 8   // Start/Stop (to GND, internal pull-up)
#define PIN_BTN_UP    9
#define PIN_BTN_DOWN  10
#define PIN_LID       11  // Lid reed switch (LOW = closed)
#define PIN_BUZZER    12

// ---------------- Settings ----------------
const float TEMP_DEFAULT_C   = 55.0;
const float TEMP_MIN_C       = 40.0;
const float TEMP_MAX_SET_C   = 65.0;
const float HYSTERESIS_C     = 2.0;
const float TEMP_CUTOFF_C    = 75.0;   // hard safety limit
const float TEMP_RESUME_C    = 60.0;   // must cool to this after a fault

const uint8_t  MOTOR_SPEED_PWM = 90;   // 0-255, keep low for low noise
const uint32_t MIX_ON_MS       = 2UL * 60UL * 1000UL;
const uint32_t MIX_OFF_MS      = 28UL * 60UL * 1000UL;
const uint32_t REVERSE_EVERY   = 3;    // reverse direction every N cycles

const uint32_t FAN_ON_MS       = 5UL * 60UL * 1000UL;
const uint32_t FAN_OFF_MS      = 25UL * 60UL * 1000UL;
const uint32_t BATCH_HOURS     = 48;

// ---------------- State ----------------
enum State { IDLE, RUNNING, FAULT, DONE };
State state = IDLE;

OneWire oneWire(PIN_TEMP);
DallasTemperature sensors(&oneWire);
LiquidCrystal_I2C lcd(0x27, 16, 2);   // try 0x3F if screen stays blank

float tempC = 0;
float targetC = TEMP_DEFAULT_C;
bool heaterOn = false, fanOn = false, motorOn = false;
bool motorDirFwd = true;
uint32_t cycleCount = 0;
uint32_t batchStartMs = 0, motorTimer = 0, fanTimer = 0, lcdTimer = 0, tempTimer = 0;
const char *faultMsg = "";

// ---------------- Helpers ----------------
bool pressed(uint8_t pin) {
  static uint32_t last[20];
  if (digitalRead(pin) == LOW && millis() - last[pin] > 250) {
    last[pin] = millis();
    return true;
  }
  return false;
}

void beep(uint16_t ms) {
  digitalWrite(PIN_BUZZER, HIGH);
  delay(ms);
  digitalWrite(PIN_BUZZER, LOW);
}

void setHeater(bool on) { heaterOn = on; digitalWrite(PIN_HEATER, on ? HIGH : LOW); }
void setFan(bool on)    { fanOn = on;    digitalWrite(PIN_FAN, on ? HIGH : LOW); }

void setMotor(bool on) {
  motorOn = on;
  if (on) {
    digitalWrite(PIN_MOTOR_DIR, motorDirFwd ? HIGH : LOW);
    analogWrite(PIN_MOTOR_PWM, MOTOR_SPEED_PWM);
  } else {
    analogWrite(PIN_MOTOR_PWM, 0);
  }
}

void allOff() { setHeater(false); setMotor(false); setFan(false); }

void enterFault(const char *msg) {
  allOff();
  faultMsg = msg;
  state = FAULT;
  beep(500);
}

bool lidClosed() { return digitalRead(PIN_LID) == LOW; }

// ---------------- Setup ----------------
void setup() {
  pinMode(PIN_HEATER, OUTPUT);
  pinMode(PIN_FAN, OUTPUT);
  pinMode(PIN_MOTOR_PWM, OUTPUT);
  pinMode(PIN_MOTOR_DIR, OUTPUT);
  pinMode(PIN_BUZZER, OUTPUT);
  pinMode(PIN_BTN_START, INPUT_PULLUP);
  pinMode(PIN_BTN_UP, INPUT_PULLUP);
  pinMode(PIN_BTN_DOWN, INPUT_PULLUP);
  pinMode(PIN_LID, INPUT_PULLUP);
  allOff();

  Serial.begin(9600);
  sensors.begin();
  sensors.setWaitForConversion(false);
  sensors.requestTemperatures();

  lcd.init();
  lcd.backlight();
  lcd.print("Compost Machine");
  lcd.setCursor(0, 1);
  lcd.print("Ready");
  delay(1500);
}

// ---------------- Loop ----------------
void loop() {
  uint32_t now = millis();

  // Read temperature every 1 s (non-blocking)
  if (now - tempTimer >= 1000) {
    tempTimer = now;
    float t = sensors.getTempCByIndex(0);
    sensors.requestTemperatures();
    if (t == DEVICE_DISCONNECTED_C || t < -20) {
      if (state == RUNNING) enterFault("SENSOR ERROR");
    } else {
      tempC = t;
    }
  }

  // Safety checks (always active)
  if (state == RUNNING) {
    if (tempC >= TEMP_CUTOFF_C) enterFault("OVER TEMP");
    if (!lidClosed()) { allOff(); }   // pause while lid open
  }

  switch (state) {
    case IDLE:    handleIdle(now);    break;
    case RUNNING: handleRunning(now); break;
    case FAULT:   handleFault();      break;
    case DONE:    handleDone();       break;
  }

  updateDisplay(now);
}

void handleIdle(uint32_t now) {
  if (pressed(PIN_BTN_UP))   targetC = min(targetC + 1.0f, TEMP_MAX_SET_C);
  if (pressed(PIN_BTN_DOWN)) targetC = max(targetC - 1.0f, TEMP_MIN_C);
  if (pressed(PIN_BTN_START)) {
    if (!lidClosed()) { beep(100); return; }
    batchStartMs = now;
    motorTimer = fanTimer = now;
    cycleCount = 0;
    state = RUNNING;
    beep(150);
  }
}

void handleRunning(uint32_t now) {
  if (pressed(PIN_BTN_START)) { allOff(); state = IDLE; beep(150); return; }

  // Batch finished?
  if ((now - batchStartMs) >= BATCH_HOURS * 3600000UL) {
    allOff();
    state = DONE;
    return;
  }

  if (!lidClosed()) return;   // everything stays off while lid is open

  // Heater: ON/OFF with hysteresis
  if (tempC < targetC - HYSTERESIS_C)      setHeater(true);
  else if (tempC > targetC + HYSTERESIS_C) setHeater(false);

  // Mixing: timed duty cycle
  if (motorOn && now - motorTimer >= MIX_ON_MS) {
    setMotor(false);
    motorTimer = now;
  } else if (!motorOn && now - motorTimer >= MIX_OFF_MS) {
    cycleCount++;
    if (cycleCount % REVERSE_EVERY == 0) motorDirFwd = !motorDirFwd;
    setMotor(true);
    motorTimer = now;
  }

  // Odour ventilation: timed fan
  if (fanOn && now - fanTimer >= FAN_ON_MS) {
    setFan(false);
    fanTimer = now;
  } else if (!fanOn && now - fanTimer >= FAN_OFF_MS) {
    setFan(true);
    fanTimer = now;
  }
}

void handleFault() {
  allOff();
  if (tempC < TEMP_RESUME_C && pressed(PIN_BTN_START)) {
    state = IDLE;
  }
}

void handleDone() {
  allOff();
  static uint32_t lastBeep = 0;
  if (millis() - lastBeep > 5000) { beep(80); lastBeep = millis(); }
  if (pressed(PIN_BTN_START)) state = IDLE;
}

// ---------------- Display ----------------
void updateDisplay(uint32_t now) {
  if (now - lcdTimer < 500) return;
  lcdTimer = now;
  char l1[17], l2[17];
  char tbuf[8], gbuf[8];
  dtostrf(tempC, 4, 1, tbuf);
  dtostrf(targetC, 2, 0, gbuf);

  switch (state) {
    case IDLE:
      snprintf(l1, sizeof(l1), "IDLE T:%s C", tbuf);
      snprintf(l2, sizeof(l2), "Set:%sC START=go", gbuf);
      break;
    case RUNNING: {
      uint32_t hrs = (now - batchStartMs) / 3600000UL;
      snprintf(l1, sizeof(l1), "T:%s/%sC %c%c", tbuf, gbuf,
               heaterOn ? 'H' : '-', fanOn ? 'F' : '-');
      snprintf(l2, sizeof(l2), "%s Mix:%s %luh",
               lidClosed() ? "RUN" : "LID", motorOn ? "ON " : "off", hrs);
      break;
    }
    case FAULT:
      snprintf(l1, sizeof(l1), "FAULT!");
      snprintf(l2, sizeof(l2), "%-16s", faultMsg);
      break;
    default:
      snprintf(l1, sizeof(l1), "BATCH DONE");
      snprintf(l2, sizeof(l2), "Collect compost");
  }
  lcd.setCursor(0, 0); lcd.print(String(l1) + "                ");
  lcd.setCursor(0, 1); lcd.print(String(l2) + "                ");

  Serial.print(tempC); Serial.print(',');
  Serial.print(targetC); Serial.print(',');
  Serial.print(heaterOn); Serial.print(',');
  Serial.print(motorOn); Serial.print(',');
  Serial.println(fanOn);
}