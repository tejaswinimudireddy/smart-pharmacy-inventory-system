#include <RTClib.h>
#include <LiquidCrystal_I2C.h>
#include <SoftwareSerial.h>
#include <EEPROM.h>
#include <Keypad.h>



RTC_DS3231 rtc;
LiquidCrystal_I2C lcd(0x27, 16, 2);
SoftwareSerial gsm(7, 8);

const byte ROWS = 4;
const byte COLS = 4;
char keys[ROWS][COLS] = {
  {'1','2','3','A'},
  {'4','5','6','B'},
  {'7','8','9','C'},
  {'*','0','#','D'}
};

byte rowPins[ROWS] = {A0, A1, A2, A3};
byte colPins[COLS] = {5, 4, 3, 2};
Keypad keypad = Keypad(makeKeymap(keys), rowPins, colPins, ROWS, COLS);

struct Tablet {
  byte id;
  char name[10];
  char expiry[13]; // DDMMYYHHMMSS
  byte quantity;
};

struct Purchase {
  byte tabletId;
  char mobile[11];
  byte purchasedQty;
  bool sent3Min;
  bool sentNow;
  bool sentExpired;
};

Tablet tablets[10];
Purchase purchases[10];
byte numTablets = 0;
byte numPurchases = 0;

const byte MAGIC_NUMBER = 0xA5;
const int EE_MAGIC = 0;
const int EE_TABLETS_START = 1;
const int EE_PURCHASES = EE_TABLETS_START + sizeof(byte) + (sizeof(Tablet) * 10);



enum State {
  NORMAL,
  MENU_B, MENU_C,
  ADD_NAME, ADD_EXPIRY, ADD_QUANTITY,
  UPDATE_ID, UPDATE_EXPIRY, UPDATE_QUANTITY,
  PURCHASE_TABLET_ID, PURCHASE_QTY, PURCHASE_MOBILE,
  SET_YEAR, CLEAR_CONFIRM,
  DISPLAY_MENU, DISPLAY_TABLETS, DISPLAY_PURCHASES
};

State currentState = NORMAL;
char inputBuffer[13] = "";
char tempName[10] = "";
byte currentTabletId = 0;
byte currentQty = 0;
byte displayIndex = 0;
//String serialBuffer = "";
unsigned long lastCheckTime = 0;
unsigned long lastLCDUpdate = 0;
char serialBuffer[32] = "";
int serialIndex = 0;

void setup() {
  Serial.begin(9600);
  gsm.begin(9600);
  lcd.init();
  lcd.backlight();
  rtc.begin();

  lcd.setCursor(6, 0); 
  lcd.print(F("AITS"));
  
  lcd.setCursor(2, 1);
  lcd.print(F("SMART PHARMA"));
  delay(3000);
  showDateTimeOnLCD();

  Serial.println(F("=== Full Serial Control ==="));
  Serial.println(F("A = Start Purchase"));
  Serial.println(F("B = Tablet Management"));
  Serial.println(F("C = Settings"));
  Serial.println(F("D = Show All Data"));
  Serial.println(F("Keypad: Press 'A' to start purchase"));
  Serial.println(F("-------------------------------------"));

  loadFromEEPROM();
  initGSM();
}

void loop() {
  // Check reminders every minute
  if (millis() - lastCheckTime > 60000UL) {
    lastCheckTime = millis();
    checkAndSendDayReminders();
    
  }

  // Update LCD with date & time every second when idle
  if (currentState == NORMAL) {
    if (millis() - lastLCDUpdate >= 1000UL) {
      lastLCDUpdate = millis();
      showDateTimeOnLCD();
    }
  }

  // Keypad input
  char key = keypad.getKey();
  if (key) {
    handleKeypadInput(key);
  }

  // Serial management
    // Serial management (RAM-safe version)
  while (Serial.available()) {
    char c = Serial.read();
    if (c == '\n' || c == '\r') {
      if (serialIndex > 0) {
        serialBuffer[serialIndex] = '\0';  // Null-terminate
        handleSerialInput(String(serialBuffer));  // Temporary String only here
        serialIndex = 0;
        serialBuffer[0] = '\0';
      }
    } else if (c >= 32 && c <= 126 && serialIndex < 49) {
      serialBuffer[serialIndex++] = c;
    }
  }
}

void showDateTimeOnLCD() {
  DateTime now = rtc.now();

  lcd.clear();
  
  // Line 1: Date
  lcd.setCursor(0, 0);
  if (now.day() < 10) lcd.print("0");
  lcd.print(now.day());
  lcd.print("-");
  if (now.month() < 10) lcd.print("0");
  lcd.print(now.month());
  lcd.print("-");
  lcd.print(now.year());

  // Line 2: Time
  lcd.setCursor(2, 1);
  if (now.hour() < 10) lcd.print("0");
  lcd.print(now.hour());
  lcd.print(":");
  if (now.minute() < 10) lcd.print("0");
  lcd.print(now.minute());
  lcd.print(":");
  if (now.second() < 10) lcd.print("0");
  lcd.print(now.second());
}

void handleKeypadInput(char key) {
  

  // Start purchase when in NORMAL and 'A' pressed
  if (currentState == NORMAL && key == 'A') {
    startPurchase();  // Keypad purchase with LCD prompts
    return;
  }

  // Backspace with *
  if (key == '*') {
    int len = strlen(inputBuffer);
    if (len > 0) {
      inputBuffer[len - 1] = '\0';
      updateLCD();
    }
    return;
  }

  // Cancel with C
  if (key == 'C') {
    currentState = NORMAL;
    inputBuffer[0] = '\0';
    lcd.clear();
    lcd.print(F("Cancelled"));
    delay(1500);
    showDateTimeOnLCD();
    return;
  }

  // ====================== PURCHASE_TABLET_ID ======================
  if (currentState == PURCHASE_TABLET_ID) {
    if (isdigit(key)) {
      char s[2] = {key, '\0'};
      if (strlen(inputBuffer) < 2) {
        strcat(inputBuffer, s);
        updateLCD();
      }
    } else if ( key == 'B') {  // Confirm with  B
      byte id = atoi(inputBuffer);
      if (id >= 1 && id <= numTablets && tablets[id-1].quantity > 0) {
        currentTabletId = id;
        inputBuffer[0] = '\0';
        currentState = PURCHASE_QTY;

        lcd.clear();
        lcd.print(tablets[id-1].name);
        lcd.setCursor(0, 1);
        lcd.print(F("Qty (Avail:"));
        lcd.print(tablets[id-1].quantity);
        lcd.print(F("):"));
        updateLCD();
      } else {
        lcd.clear();
        lcd.print(F("Invalid"));
        
        delay(2000);
        inputBuffer[0] = '\0';
        lcd.clear();
        lcd.print(F("Tablet ID :"));
        updateLCD();
      }
    }
    return;
  }

  // ====================== PURCHASE_QTY ======================
  if (currentState == PURCHASE_QTY) {
    if (isdigit(key)) {
      char s[2] = {key, '\0'};
      if (strlen(inputBuffer) < 3) {
        strcat(inputBuffer, s);
        updateLCD();
      }
    } else if ( key == 'B') {
      byte qty = atoi(inputBuffer);
      if (qty > 0 && qty <= tablets[currentTabletId-1].quantity) {
        currentQty = qty;
        inputBuffer[0] = '\0';
        currentState = PURCHASE_MOBILE;

        lcd.clear();
        lcd.print(F("Customer Mobile:"));
        lcd.setCursor(0, 1);
        updateLCD();
      } else {
        lcd.clear();
        lcd.print(F("Invalid Quantity"));
        
        delay(1500);
        inputBuffer[0] = '\0';
        lcd.setCursor(0, 1);
        lcd.print(F("Qty (Avail:"));
        lcd.print(tablets[currentTabletId-1].quantity);
        lcd.print(F("):"));
        updateLCD();
      }
    }
    return;
  }

  // ====================== PURCHASE_MOBILE ======================
  if (currentState == PURCHASE_MOBILE) {
    if (isdigit(key)) {
      char s[2] = {key, '\0'};
      if (strlen(inputBuffer) < 10) {
        strcat(inputBuffer, s);
        updateLCD();
      }
    } else if ( key == 'B') {
      if (strlen(inputBuffer) == 10) {
        processPurchase();
      } else {
        lcd.clear();
        lcd.print(F("Need 10 digits!"));
        
        delay(1500);
        inputBuffer[0] = '\0';
        lcd.clear();
        lcd.print(F("Customer Mobile:"));
        lcd.setCursor(0, 1);
        updateLCD();
      }
    }
    return;
  }
}

void handleSerialInput(String cmd) {
  cmd.trim();
  cmd.toUpperCase();

  if (currentState == NORMAL) {
    if (cmd == "A") {
      startPurchaseSerial();
    } else if (cmd == "B") {
      showBMenu();
    } else if (cmd == "C") {
      showCMenu();
    } else if (cmd == "D") {
      showAllData();
    } else {
      Serial.println(F("Invalid: Use A, B, C, or D"));
    }

  } else if (currentState == MENU_B) {
    if (cmd == "1") startAddTablet();
    else if (cmd == "2") startUpdateTablet();
    else Serial.println(F("Invalid! Send 1 or 2"));

  } else if (currentState == MENU_C) {
    if (cmd == "1") startSetDateTime();
    else if (cmd == "2") startClearData();
    else Serial.println(F("Invalid! Send 1 or 2"));

  } else if (currentState == CLEAR_CONFIRM) {
    if (cmd == "YES") {
      clearAllData();
    } else {
      Serial.println(F("Clear cancelled."));
      currentState = NORMAL;
      showDateTimeOnLCD();
    }

  } else {
    processDataInput(cmd);
  }
}

void startPurchaseSerial() {
  if (numPurchases >= 10) {
    Serial.println(F("\nError: Maximum 10 purchases stored!"));
    return;
  }
  if (numTablets == 0) {
    Serial.println(F("\nError: No tablets added yet! Use B -> 1 to add."));
    return;
  }

  Serial.println(F("\n=== PURCHASE VIA SERIAL ==="));
  Serial.println(F("Available Tablets:"));
  for (byte i = 0; i < numTablets; i++) {
    Serial.print(F("ID "));
    Serial.print(tablets[i].id);
    Serial.print(F(": "));
    Serial.print(tablets[i].name);
    Serial.print(F(" (Qty: "));
    Serial.print(tablets[i].quantity);
    Serial.println(F(")"));
  }
  Serial.print(F("Enter Tablet ID (1-"));
  Serial.print(numTablets);
  Serial.println(F("):"));

  currentState = PURCHASE_TABLET_ID;
  inputBuffer[0] = '\0';
  showDateTimeOnLCD();  // Keep LCD clean
}

void startPurchase() {
  if (numPurchases >= 10) {
    lcd.clear(); lcd.print(F("Max 10 Sales!"));  delay(2000);
    showDateTimeOnLCD(); return;
  }
  if (numTablets == 0) {
    lcd.clear(); lcd.print(F("No Tablets Added"));  delay(2000);
    showDateTimeOnLCD(); return;
  }

  currentState = PURCHASE_TABLET_ID;
  inputBuffer[0] = '\0';
  lcd.clear();
  lcd.print(F("Tablet ID (1-10):"));
  lcd.setCursor(0, 1);
  updateLCD();
}

void showBMenu() {
  currentState = MENU_B;
  Serial.println(F("\nB Menu: Tablet Management"));
  Serial.println(F("1 = Add New Tablet"));
  Serial.println(F("2 = Update Existing Tablet"));
  Serial.println(F("Send 1 or 2"));
  showDateTimeOnLCD();  // No LCD clutter
}

void showCMenu() {
  currentState = MENU_C;
  Serial.println(F("\nC Menu: Settings"));
  Serial.println(F("1 = Set Year"));
  Serial.println(F("2 = Clear All Data"));
  Serial.println(F("Send 1 or 2"));
  showDateTimeOnLCD();
}

void showAllData() {
  Serial.println(F("\n=== SYSTEM DATA ==="));
  showAllDataSerial();
  Serial.println(F("End of data."));
  showDateTimeOnLCD();
}

void processDataInput(String input) {
  input.trim();

  // === SERIAL PURCHASE FLOW ===
  if (currentState == PURCHASE_TABLET_ID) {
    byte id = input.toInt();
    if (id >= 1 && id <= numTablets && tablets[id-1].quantity > 0) {
      currentTabletId = id;
      Serial.print(F("Selected: "));
      Serial.println(tablets[id-1].name);
      Serial.print(F("Available: "));
      Serial.println(tablets[id-1].quantity);
      Serial.println(F("Enter quantity to sell:"));
      currentState = PURCHASE_QTY;
    } else {
      Serial.println(F("Invalid ID or out of stock! Try again:"));
    }
    return;
  }

  if (currentState == PURCHASE_QTY) {
    byte qty = input.toInt();
    if (qty > 0 && qty <= tablets[currentTabletId-1].quantity) {
      currentQty = qty;
      Serial.println(F("Enter customer mobile (10 digits):"));
      currentState = PURCHASE_MOBILE;
    } else {
      Serial.println(F("Invalid quantity! Try again:"));
    }
    return;
  }

  if (currentState == PURCHASE_MOBILE) {
    if (input.length() == 10 && isAllDigits(input)) {
      strncpy(inputBuffer, input.c_str(), 10);
      inputBuffer[10] = '\0';
      processPurchase();
      currentState = NORMAL;
      showDateTimeOnLCD();
    } else {
      Serial.println(F("Invalid mobile! Must be 10 digits. Try again:"));
    }
    return;
  }
  // === END SERIAL PURCHASE ===

  strncpy(inputBuffer, input.c_str(), sizeof(inputBuffer)-1);
  inputBuffer[sizeof(inputBuffer)-1] = '\0';

  if (currentState == ADD_NAME) {
    if (input.length() == 0 || input.length() > 11) {
      Serial.println(F("Invalid name! (1-11 chars)"));
      return;
    }
    strncpy(tempName, input.c_str(), sizeof(tempName)-1);
    tempName[sizeof(tempName)-1] = '\0';
    Serial.println(F("Enter expiry (DDMMYYHHMMSS - 12 digits):"));
    currentState = ADD_EXPIRY;

  } else if (currentState == ADD_EXPIRY) {
    if (input.length() == 12 && isAllDigits(input)) {
      strcpy(tablets[numTablets].expiry, input.c_str());
      Serial.println(F("Enter quantity:"));
      currentState = ADD_QUANTITY;
    } else {
      Serial.println(F("Invalid expiry! Must be 12 digits."));
    }

  } else if (currentState == ADD_QUANTITY) {
    byte qty = input.toInt();
    if (qty > 0 && qty <= 255) {
      strcpy(tablets[numTablets].name, tempName);
      tablets[numTablets].quantity = qty;
      tablets[numTablets].id = numTablets + 1;
      numTablets++;
      saveToEEPROM();
      Serial.println(F("\nTablet Added Successfully!"));
      printTabletDetails(numTablets - 1);
      currentState = NORMAL;
      showDateTimeOnLCD();
    } else {
      Serial.println(F("Invalid quantity!"));
    }

  } else if (currentState == UPDATE_ID) {
    byte id = input.toInt();
    if (id > 0 && id <= numTablets) {
      currentTabletId = id;
      Serial.println(F("\nCurrent Tablet:"));
      printTabletDetails(id - 1);
      Serial.println(F("Enter new expiry (12 digits or press Enter to skip):"));
      currentState = UPDATE_EXPIRY;
    } else {
      Serial.println(F("Invalid ID!"));
    }

  } else if (currentState == UPDATE_EXPIRY) {
    if (input.length() == 12 && isAllDigits(input)) {
      strcpy(tablets[currentTabletId-1].expiry, input.c_str());
      Serial.println(F("Expiry updated."));
    } else if (input.length() == 0) {
      Serial.println(F("Expiry unchanged."));
    } else {
      Serial.println(F("Invalid expiry!"));
    }
    Serial.println(F("Enter new quantity:"));
    currentState = UPDATE_QUANTITY;

  } else if (currentState == UPDATE_QUANTITY) {
    byte qty = input.toInt();
    if (qty <= 255) {
      tablets[currentTabletId-1].quantity = qty;
      saveToEEPROM();
      Serial.println(F("\nTablet Updated Successfully!"));
      printTabletDetails(currentTabletId - 1);
      currentState = NORMAL;
      showDateTimeOnLCD();
    } else {
      Serial.println(F("Invalid quantity!"));
    }

  } else if (currentState == SET_YEAR) {
    int y = input.toInt();
    if (y >= 2000 && y <= 2100) {
      DateTime now = rtc.now();
      rtc.adjust(DateTime(y, now.month(), now.day(), now.hour(), now.minute(), now.second()));
      Serial.println(F("\nYear updated successfully!"));
      currentState = NORMAL;
      showDateTimeOnLCD();
    } else {
      Serial.println(F("Invalid year! (2000-2100)"));
    }
  }
}

void printTabletDetails(byte index) {
  Tablet* t = &tablets[index];
  Serial.print(F("ID:")); Serial.print(t->id);
  Serial.print(F(" Name:")); Serial.print(t->name);
  Serial.print(F(" Exp:"));
  Serial.print(t->expiry[0]); Serial.print(t->expiry[1]); Serial.print("-");
  Serial.print(t->expiry[2]); Serial.print(t->expiry[3]); Serial.print("-20");
  Serial.print(t->expiry[4]); Serial.print(t->expiry[5]);
  Serial.print(F(" "));
  Serial.print(t->expiry[6]); Serial.print(t->expiry[7]); Serial.print(":");
  Serial.print(t->expiry[8]); Serial.print(t->expiry[9]); Serial.print(":");
  Serial.print(t->expiry[10]); Serial.print(t->expiry[11]);
  Serial.print(F(" Qty:")); Serial.println(t->quantity);
}

void processPurchase() {
  tablets[currentTabletId-1].quantity -= currentQty;

  strcpy(purchases[numPurchases].mobile, inputBuffer);
  purchases[numPurchases].tabletId = currentTabletId;
  purchases[numPurchases].purchasedQty = currentQty;
  purchases[numPurchases].sent3Min = false;
  purchases[numPurchases].sentNow = false;
  purchases[numPurchases].sentExpired = false;
  numPurchases++;

  saveToEEPROM();

  Tablet* t = &tablets[currentTabletId-1];
  char msg[120];
  snprintf(msg, sizeof(msg),
    "Thank you! Bought %d %s\nExpiry: %c%c-%c%c-20%c%c %c%c:%c%c:%c%c\nTAKE CARE OF YOUR HEALTH & \nTake on time!\nAITS SMART PHARMA",
    currentQty, t->name,
    t->expiry[0],t->expiry[1],t->expiry[2],t->expiry[3],t->expiry[4],t->expiry[5],
    t->expiry[6],t->expiry[7],t->expiry[8],t->expiry[9],t->expiry[10],t->expiry[11]);

  Serial.println(F("\n>>> SMS Sent to Customer!"));
  Serial.println(msg);
  sendSMS(inputBuffer, msg);

  lcd.clear();
  lcd.print(F("Sold: "));
  lcd.print(currentQty);
  lcd.print(F(" "));
  lcd.print(t->name);
  lcd.setCursor(0, 1);
  lcd.print(F("Thank You!"));
  
  delay(3000);

  currentState = NORMAL;
  inputBuffer[0] = '\0';
  showDateTimeOnLCD();
}

void clearAllData() {
  numTablets = 0;
  numPurchases = 0;
  saveToEEPROM();
  Serial.println(F("\nAll data cleared successfully!"));
  lcd.clear(); lcd.print(F("Data Cleared"));
  delay(2000); showDateTimeOnLCD();
  currentState = NORMAL;
}

void showAllDataSerial() {
  Serial.println(F("\n=== TABLETS ==="));
  if (numTablets == 0) Serial.println(F("Empty"));
  else for (byte i = 0; i < numTablets; i++) printTabletDetails(i);

  Serial.println(F("\n=== PURCHASE HISTORY ==="));
  if (numPurchases == 0) Serial.println(F("Empty"));
  else {
    for (byte i = 0; i < numPurchases; i++) {
      Tablet* t = nullptr;
      for (byte j = 0; j < numTablets; j++) 
        if (tablets[j].id == purchases[i].tabletId) { t = &tablets[j]; break; }
      Serial.print(F("Sale #")); Serial.print(i+1);
      Serial.print(F(" ID")); Serial.print(purchases[i].tabletId);
      if (t) Serial.print(F(" (")); Serial.print(t->name); Serial.print(F(")"));
      Serial.print(F(" Qty:")); Serial.print(purchases[i].purchasedQty);
      Serial.print(F(" Mobile:")); Serial.println(purchases[i].mobile);
    }
  }
  Serial.println(F("-------------------------------------"));
}

bool isAllDigits(String s) {
  for (size_t i = 0; i < s.length(); i++) 
    if (!isdigit(s[i])) return false;
  return true;
}

void updateLCD() {
  lcd.setCursor(0, 1);
  lcd.print(F("                "));
  lcd.setCursor(0, 1);
  lcd.print(inputBuffer);
}

void checkAndSendDayReminders() {  // Renamed for clarity
  DateTime now = rtc.now();

  for (byte i = 0; i < numPurchases; i++) {
    Tablet* t = nullptr;
    for (byte j = 0; j < numTablets; j++) 
      if (tablets[j].id == purchases[i].tabletId) { t = &tablets[j]; break; }
    if (!t) continue;

    // Parse expiry string: DDMMYYHHMMSS → full DateTime
    int expDay   = (t->expiry[0]-'0')*10 + (t->expiry[1]-'0');
    int expMonth = (t->expiry[2]-'0')*10 + (t->expiry[3]-'0');
    int expYear  = 2000 + (t->expiry[4]-'0')*10 + (t->expiry[5]-'0');
    int expHour  = (t->expiry[6]-'0')*10 + (t->expiry[7]-'0');
    int expMin   = (t->expiry[8]-'0')*10 + (t->expiry[9]-'0');
    int expSec   = (t->expiry[10]-'0')*10 + (t->expiry[11]-'0');

    DateTime expDate(expYear, expMonth, expDay, expHour, expMin, expSec);

    // Calculate days left (positive = still valid, 0 = expires today, negative = already expired)
    long secondsLeft = expDate.unixtime() - now.unixtime();
    long daysLeft = secondsLeft / 86400L;  // 86400 seconds in a day

    char msg[120];
    bool sent = false;

    // 3 days left reminder
    if (daysLeft == 3 && !purchases[i].sent3Min) {  // reused flag name, but now means "3 days"
      snprintf(msg, sizeof(msg),
        "!!! ALERT !!!\n%d %s expires in 3 days!\nExpiry: %02d-%02d-%04d %02d:%02d\n** TAKE BEFORE EXPIRY **",
        purchases[i].purchasedQty, t->name, expDay, expMonth, expYear, expHour, expMin);
      sent = true;
      purchases[i].sent3Min = true;
    }
    // 1 day left urgent reminder
    else if (daysLeft == 1 && !purchases[i].sentNow) {  // reused flag, now means "1 day"
      snprintf(msg, sizeof(msg),
        "!!! URGENT !!!\n%d %s expires TOMORROW!\nExpiry: %02d-%02d-%04d %02d:%02d",
        purchases[i].purchasedQty, t->name, expDay, expMonth, expYear, expHour, expMin);
      sent = true;
      purchases[i].sentNow = true;
    }
    // Expired today or already expired
    else if (daysLeft <= 0 && !purchases[i].sentExpired) {
      snprintf(msg, sizeof(msg),
        "EXPIRED: %d %s has expired!\nExpiry was: %02d-%02d-%04d %02d:%02d",
        purchases[i].purchasedQty, t->name, expDay, expMonth, expYear, expHour, expMin);
      sent = true;
      purchases[i].sentExpired = true;
      saveToEEPROM();  // Save the flag so it won't resend every minute
    }

    if (sent) {
      Serial.println(F("\n>>> Reminder SMS Sent!"));
      Serial.println(msg);
      sendSMS(purchases[i].mobile, msg);
    }
  }
}

void sendSMS(const char* number, const char* message) {
  gsm.println(F("AT+CMGF=1")); delay(1000);
  gsm.print(F("AT+CMGS=\"+91")); gsm.print(number); gsm.println("\""); delay(1000);
  gsm.print(message); delay(1000);
  gsm.write(26); delay(3000);
}

void initGSM() {
  gsm.println(F("AT")); delay(1000);
  gsm.println(F("AT+CMGF=1")); delay(1000);
}

void loadFromEEPROM() {
  byte magic = EEPROM.read(EE_MAGIC);
  if (magic != MAGIC_NUMBER) {
    Serial.println(F("\nFresh start - no saved data."));
    numTablets = 0;
    numPurchases = 0;
    saveToEEPROM();
    return;
  }

  EEPROM.get(EE_TABLETS_START, numTablets);
  if (numTablets > 10) numTablets = 0;
  if (numTablets > 0) EEPROM.get(EE_TABLETS_START + sizeof(byte), tablets);

  EEPROM.get(EE_PURCHASES, numPurchases);
  if (numPurchases > 10) numPurchases = 0;
  if (numPurchases > 0) EEPROM.get(EE_PURCHASES + sizeof(byte), purchases);

  Serial.print(F("Loaded ")); Serial.print(numTablets);
  Serial.print(F(" tablets, ")); Serial.print(numPurchases);
  Serial.println(F(" purchases."));
}

void saveToEEPROM() {
  EEPROM.update(EE_MAGIC, MAGIC_NUMBER);
  EEPROM.put(EE_TABLETS_START, numTablets);
  EEPROM.put(EE_TABLETS_START + sizeof(byte), tablets);
  EEPROM.put(EE_PURCHASES, numPurchases);
  EEPROM.put(EE_PURCHASES + sizeof(byte), purchases);
  Serial.println(F("Data saved to EEPROM."));
}

void startAddTablet() {
  if (numTablets >= 10) { 
    Serial.println(F("\nMaximum 10 tablets allowed!")); 
    currentState = NORMAL;
    return; 
  }
  Serial.println(F("\nEnter tablet name (max 11 chars):"));
  currentState = ADD_NAME;
  inputBuffer[0] = '\0';
  tempName[0] = '\0';
  showDateTimeOnLCD();
}

void startUpdateTablet() {
  if (numTablets == 0) {
    Serial.println(F("\nNo tablets to update!"));
    currentState = NORMAL;
    showDateTimeOnLCD();
    return;
  }
  Serial.println(F("\nEnter Tablet ID to update:"));
  currentState = UPDATE_ID;
  inputBuffer[0] = '\0';
  showDateTimeOnLCD();
}

void startSetDateTime() {
  Serial.println(F("\nEnter new year (YYYY):"));
  currentState = SET_YEAR;
  inputBuffer[0] = '\0';
  showDateTimeOnLCD();
}

void startClearData() {
  currentState = CLEAR_CONFIRM;
  Serial.println(F("\n!!! WARNING !!! Type YES to clear all data"));
  showDateTimeOnLCD();
}
