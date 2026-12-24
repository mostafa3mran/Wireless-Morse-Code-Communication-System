# Wireless-Morse-Code-Communication-System
A Wireless Morse Code Communication System using Arduino Uno and NRF24L01 wireless transceiver modules. The project enables two-way (Half-Duplex) wireless communication by transmitting and receiving messages encoded in Morse Code (Dots and Dashes) using 2.4 GHz radio frequency technology.
/*
  جهازا Morse (Arduino + nRF24L01 + لوحة الأدابتر)
  نفس الكود يترفع على الجهازين، وبتغيّر سطر UNIT بس:
     UNIT 0  -> جهاز TX
     UNIT 1  -> جهاز RX
  الجهازين الاتنين بيرسلوا ويستقبلوا (زي المحاكاة).

  المكتبات المطلوبة (Library Manager):
     RF24 (by TMRh20)
     LiquidCrystal I2C (by Frank de Brabander)

  التوصيل (Arduino Uno / Nano):
     نفس توصيل nRF24L01 بس عن طريق الأدابتر:
     الأدابتر   ->  Arduino
     VCC        ->  5V   (الأدابتر فيه منظم 3.3V جوّاه، فمفيش خطر)
     GND        ->  GND
     CE         ->  D9
     CSN        ->  D10
     SCK        ->  D13
     MOSI       ->  D11
     MISO       ->  D12
     IRQ        ->  (سيبه فاضي)

     الأزرار (بين البن و GND، من غير مقاومات لأن INPUT_PULLUP):
     KEY  -> D2     DOT  -> D3     DASH -> D4     END -> D5
     SPC  -> D6     DEL  -> A0     CLR  -> A1
     بازر -> D7     LED  -> D8 (مع مقاومة 220Ω)
     شاشة LCD 16x2 I2C: SDA -> A4 ، SCL -> A5 ، VCC -> 5V
*/

#include <SPI.h>
#include <Wire.h>
#include <RF24.h>
#include <LiquidCrystal_I2C.h>

#define UNIT 1                 // جهاز RX

// ---------- البنات ----------
const uint8_t PIN_CE  = 9;
const uint8_t PIN_CSN = 10;
const uint8_t PIN_BUZ = 7;
const uint8_t PIN_LED = 8;

enum { B_KEY, B_DOT, B_DASH, B_END, B_SPC, B_DEL, B_CLR, B_COUNT };
const uint8_t BTN_PIN[B_COUNT] = { 2, 3, 4, 5, 6, A0, A1 };

// ---------- التوقيتات (نفس المحاكاة) ----------
const unsigned long DASH_MS = 250;    // أقل من كده نقطة، أكتر شرطة
const unsigned long LGAP_MS = 700;    // سكوت = نهاية حرف
const unsigned long WGAP_MS = 1800;   // سكوت = مسافة
const unsigned long DEBOUNCE_MS = 25;

// ---------- أوامر خاصة في الراديو ----------
const char CMD_DEL = 0x08;
const char CMD_CLR = 0x0C;

// ---------- الأجهزة ----------
RF24 radio(PIN_CE, PIN_CSN);
LiquidCrystal_I2C lcd(0x27, 16, 2);   // لو الشاشة ماشتغلتش جرّب 0x3F
const byte ADDR[2][6] = { "MRS_T", "MRS_R" };

// ---------- جدول Morse: A-Z ثم 0-9 ----------
const char* const MORSE[36] = {
  ".-", "-...", "-.-.", "-..", ".", "..-.", "--.", "....", "..", ".---",
  "-.-", ".-..", "--", "-.", "---", ".--.", "--.-", ".-.", "...", "-",
  "..-", "...-", ".--", "-..-", "-.--", "--..",
  "-----", ".----", "..---", "...--", "....-", ".....", "-....", "--...", "---..", "----."
};

char decodeSymbol(const char* s) {
  for (uint8_t i = 0; i < 36; i++) {
    if (strcmp(s, MORSE[i]) == 0) return i < 26 ? char('A' + i) : char('0' + i - 26);
  }
  return '?';
}

// ---------- الحالة ----------
char symbol[8] = "";
uint8_t symLen = 0;
unsigned long ps = 0, rt = 0;
bool keyDown = false, ld = true, wd = true, manual = false;

char sentTxt[17] = "";                 // آخر 16 حرف اتبعتوا
char inRows[2][17];                    // الشاشة وقت الاستقبال
uint8_t inX = 0, inY = 0;
bool inView = false;                   // false = شاشة الإرسال ، true = شاشة الاستقبال
unsigned long clearInAt = 0;
bool dirty = true;

unsigned long ledOffAt = 0, beepOffAt = 0;

// ---------- أزرار بـ debounce ----------
bool bState[B_COUNT], bRaw[B_COUNT];
unsigned long bTime[B_COUNT];

void initButtons() {
  for (uint8_t i = 0; i < B_COUNT; i++) {
    pinMode(BTN_PIN[i], INPUT_PULLUP);
    bState[i] = bRaw[i] = false;
    bTime[i] = 0;
  }
}

// يرجّع 1 لما الزرار يتداس، -1 لما يتسيب، 0 مفيش تغيير
int8_t buttonEvent(uint8_t i) {
  bool raw = (digitalRead(BTN_PIN[i]) == LOW);
  unsigned long now = millis();
  if (raw != bRaw[i]) { bRaw[i] = raw; bTime[i] = now; }
  if ((now - bTime[i]) >= DEBOUNCE_MS && raw != bState[i]) {
    bState[i] = raw;
    return raw ? 1 : -1;
  }
  return 0;
}

// ---------- صوت وضوء ----------
void beepOn()  { tone(PIN_BUZ, 650); }
void beepOff() { noTone(PIN_BUZ); }
void beepFor(unsigned ms) { beepOn(); beepOffAt = millis() + ms; }
void ledFor(unsigned ms)  { digitalWrite(PIN_LED, HIGH); ledOffAt = millis() + ms; }

void chime() {
  const uint16_t f[4] = { 1000, 1200, 1000, 1200 };
  for (uint8_t i = 0; i < 4; i++) { tone(PIN_BUZ, f[i]); delay(70); }
  noTone(PIN_BUZ);
}

// ---------- راديو ----------
void radioSend(char c) {
  radio.stopListening();
  radio.write(&c, 1);
  radio.startListening();
}

void pushSent(char c) {
  uint8_t n = strlen(sentTxt);
  if (n >= 16) { memmove(sentTxt, sentTxt + 1, 15); n = 15; }
  sentTxt[n] = c;
  sentTxt[n + 1] = 0;
}

void sendChar(char c) {
  pushSent(c);
  inView = false;
  radioSend(c);
  ledFor(120);
  dirty = true;
}

void clearInbox() {
  memset(inRows, ' ', sizeof(inRows));
  inRows[0][16] = inRows[1][16] = 0;
  inX = inY = 0;
}

void receiveChar(char c) {
  if (c == CMD_CLR) { clearInbox(); sentTxt[0] = 0; inView = true; dirty = true; return; }
  if (c == CMD_DEL) {
    if (inX > 0) inX--; else if (inY > 0) { inY--; inX = 15; }
    inRows[inY][inX] = ' ';
    inView = true; dirty = true; return;
  }
  chime();
  ledFor(500);
  if (!inView || (inX == 0 && inY == 0)) clearInbox();
  inView = true;
  inRows[inY][inX] = c;
  if (++inX >= 16) {
    inX = 0;
    if (++inY >= 2) { inY = 0; clearInAt = millis() + 1500; }
  }
  dirty = true;
}

// ---------- منطق Morse ----------
void endLetter() {
  if (symLen > 0) {
    sendChar(decodeSymbol(symbol));
    symLen = 0; symbol[0] = 0;
    dirty = true;
  }
}

void addSymbol(char s) {
  if (symLen < 6) { symbol[symLen++] = s; symbol[symLen] = 0; }
  dirty = true;
}

void deleteLast() {
  if (symLen > 0) {
    symbol[--symLen] = 0;
    rt = millis();
    if (symLen == 0) { ld = wd = true; manual = false; }
  } else if (sentTxt[0]) {
    sentTxt[strlen(sentTxt) - 1] = 0;
    radioSend(CMD_DEL);
  }
  inView = false;
  dirty = true;
}

void clearAll() {
  sentTxt[0] = 0; symLen = 0; symbol[0] = 0;
  clearInbox();
  ld = wd = true; manual = false;
  radioSend(CMD_CLR);
  inView = false;
  dirty = true;
}

// ---------- الشاشة ----------
void drawLcd() {
  lcd.setCursor(0, 0);
  if (inView) {
    lcd.print(inRows[0]);
    lcd.setCursor(0, 1);
    lcd.print(inRows[1]);
  } else {
    char l0[17];
    if (symLen) snprintf(l0, sizeof(l0), "%-16s", symbol);
    else        snprintf(l0, sizeof(l0), "%-16s", sentTxt[0] ? "" : "Ready");
    char l1[17];
    snprintf(l1, sizeof(l1), "%-16s", sentTxt);
    lcd.print(l0);
    lcd.setCursor(0, 1);
    lcd.print(l1);
  }
  dirty = false;
}

// ---------- setup / loop ----------
void setup() {
  pinMode(PIN_LED, OUTPUT);
  pinMode(PIN_BUZ, OUTPUT);
  initButtons();
  clearInbox();

  lcd.init();
  lcd.backlight();
  lcd.setCursor(0, 0);
  lcd.print(UNIT ? "RX Unit" : "TX Unit");

  if (!radio.begin()) {                // لو الأدابتر/الموديول مش متوصل صح
    lcd.setCursor(0, 1);
    lcd.print("nRF24 ERROR!");
    while (true) { digitalWrite(PIN_LED, !digitalRead(PIN_LED)); delay(250); }
  }
  radio.setPALevel(RF24_PA_LOW);       // مع الأدابتر و 5V ممكن ترفعها لـ RF24_PA_HIGH
  radio.setDataRate(RF24_250KBPS);     // أبعد مدى
  radio.setChannel(108);
  radio.setAutoAck(true);
  radio.setRetries(5, 15);
  radio.openWritingPipe(ADDR[UNIT]);
  radio.openReadingPipe(1, ADDR[1 - UNIT]);
  radio.startListening();

  delay(800);
  lcd.clear();
  if (UNIT) { inView = true; strcpy(inRows[0], "Waiting...      "); }
  dirty = true;
}

void loop() {
  unsigned long now = millis();

  // --- المفتاح (Morse Key) ---
  int8_t e = buttonEvent(B_KEY);
  if (e == 1) {
    keyDown = true; manual = false; ld = wd = false;
    ps = now; beepOn(); digitalWrite(PIN_LED, HIGH); inView = false;
  } else if (e == -1 && keyDown) {
    keyDown = false; beepOff(); digitalWrite(PIN_LED, LOW);
    rt = now;
    addSymbol((now - ps) < DASH_MS ? '.' : '-');
  }

  // --- أزرار D3..D6 ---
  if (buttonEvent(B_DOT) == 1)  { manual = true; ld = wd = false; rt = now; addSymbol('.'); beepFor(90);  ledFor(90);  inView = false; }
  if (buttonEvent(B_DASH) == 1) { manual = true; ld = wd = false; rt = now; addSymbol('-'); beepFor(300); ledFor(300); inView = false; }
  if (buttonEvent(B_END) == 1)  { beepFor(90); endLetter(); manual = false; ld = wd = true; }
  if (buttonEvent(B_SPC) == 1)  { beepFor(90); endLetter(); sendChar(' '); manual = false; ld = wd = true; }
  if (buttonEvent(B_DEL) == 1)  { beepFor(60); deleteLast(); }
  if (buttonEvent(B_CLR) == 1)  { beepFor(60); clearAll(); }

  // --- نهاية الحرف / المسافة تلقائي ---
  if (!keyDown && !ld && !manual && (now - rt) > LGAP_MS) { endLetter(); ld = true; }
  if (!keyDown && ld && !wd && (now - rt) > WGAP_MS)      { sendChar(' '); wd = true; }

  // --- استقبال ---
  while (radio.available()) {
    char c;
    radio.read(&c, 1);
    receiveChar(c);
  }

  // --- مؤقتات الـ LED والبازر والشاشة ---
  if (ledOffAt && now > ledOffAt && !keyDown)  { digitalWrite(PIN_LED, LOW); ledOffAt = 0; }
  if (beepOffAt && now > beepOffAt && !keyDown) { beepOff(); beepOffAt = 0; }
  if (clearInAt && now > clearInAt) { clearInbox(); clearInAt = 0; dirty = true; }

  if (dirty) drawLcd();
}
