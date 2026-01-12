#include <7semi_DS18B20.h>
#include <DashioESP.h>
#include <DashioProvisionESP.h>

#define PWM_Pin 7  // PWM pin 7
float t1 = 0;
float t2 = 0;
uint8_t addr[8];
DashDevice dashDevice("ESP32_Type");
DashBLE ble_con(&dashDevice, true);
DS18B20_7semi sensor1(12);  // data pin 12
DS18B20_7semi sensor2(8);   // data pin 8
float knobValue = 0;
bool oneSecond = false;  // Set by timer every second.
uint16_t MotroPWM = 1;
uint16_t MotroPWM_Set = 1;

void oneSecondTimerTask(void *parameters) {
  for (;;) {
    vTaskDelay(500 / portTICK_PERIOD_MS);
    oneSecond = true;
  }
}

void Init_T1() {
  if (!sensor1.begin()) {
    uint8_t count1 = sensor1.searchDevices();
    if (sensor1.getAddress(0, addr)) {
      sensor1.setResolution(addr, 12);
    }
    Serial.print("Ch1 Found devices: ");
    Serial.println(count1);
  } else {
    Serial.println("Ch1 no DS18B20 found!");
  }
}
void Init_T2() {
  if (!sensor2.begin()) {
    uint8_t count2 = sensor2.searchDevices();
    if (sensor2.getAddress(0, addr)) {
      sensor2.setResolution(addr, 12);
    }
    Serial.print("Ch2 Found devices: ");
    Serial.println(count2);
  } else {
    Serial.println("Ch2 no DS18B20 found!");
  }
}

void onIncomingMessageCallback(MessageData *messageData) {
  switch (messageData->control) {
    case status:
      ble_con.sendMessage(dashDevice.getKnobDialMessage("KB1", knobValue));
      break;
    case knob:
      if (messageData->idStr == "KB1") {
        knobValue = messageData->payloadStr.toFloat();
        MotroPWM_Set = (int)(knobValue * 10.22);
        if (MotroPWM_Set < 1)
          MotroPWM_Set = 1;
        if (MotroPWM != MotroPWM_Set) {
          ledcFade(PWM_Pin, MotroPWM, MotroPWM_Set, 1000);
          if (MotroPWM < MotroPWM_Set) {
            rgbLedWrite(21, 100, 0, 0);  // RED
          } else if (MotroPWM > MotroPWM_Set) {
            rgbLedWrite(21, 0, 100, 0);  // GREEN
          }
          MotroPWM = MotroPWM_Set;
          ble_con.sendMessage(dashDevice.getKnobDialMessage("KB1", knobValue));
        }
      }
      break;
  }
}
void setup() {
  Serial.begin(115200);
  pinMode(PWM_Pin, OUTPUT);
  ledcAttachChannel(PWM_Pin, 10000, 10, 0);  //10kHz, 10bit (1024)
  ledcWriteChannel(0, 1);                    //Write minimum PWM
  ble_con.begin();
  dashDevice.setup(ble_con.macAddress(), "T Sensor");  // unique deviceID, and device name
  ble_con.setCallback(&onIncomingMessageCallback);
  // Setup 1 second timer task
  xTaskCreate(
    oneSecondTimerTask,
    "One Second",
    1024,  // stack size
    NULL,
    1,    // priority
    NULL  // task handle
  );
  delay(500);
  Init_T1();
  Init_T2();
}
void loop() {
  ble_con.run();
  if (oneSecond) {  // Tasks to occur every second
    if (sensor1.searchDevices() == 1) {
      if (sensor1.getAddress(0, addr)) {
        t1 = sensor1.readTemperature(addr);
      }
    } else {
      Init_T1();
    }
    if (sensor2.searchDevices() == 1) {
      if (sensor2.getAddress(0, addr)) {
        t2 = sensor2.readTemperature(addr);
      }
    } else {
      Init_T2();
    }
    oneSecond = false;
    //ble_con.sendMessage(dashDevice.getDialMessage("DL1", t1));
    //ble_con.sendMessage(dashDevice.getDialMessage("DL2", t2));
    ble_con.sendMessage(dashDevice.getTextBoxMessage("TB1", t1));
    ble_con.sendMessage(dashDevice.getTextBoxMessage("TB2", t2));
    ble_con.sendMessage(dashDevice.getKnobDialMessage("KB1", knobValue));
    ble_con.sendMessage(dashDevice.getTimeGraphPoint("TG1", "T1", t1));
    ble_con.sendMessage(dashDevice.getTimeGraphPoint("TG2", "T2", t2));
    rgbLedWrite(21, 0, 0, 100);  // Blue
    delay(5);
    rgbLedWrite(21, 0, 0, 0);  // Black
  }
}
