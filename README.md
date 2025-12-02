# Smart-Health-Monitoring-ESP32
#A complete ESP32-based Smart Health Monitoring System that measures Heart Rate, SpO2, Body Temperature, Room Temperature, and Humidity using MAX30100, DS18B20, and DHT11 sensors with real-time serial data output and IoT-ready architecture.

#include <Wire.h>
#include "MAX30100_PulseOximeter.h"
#include <OneWire.h>
#include <DallasTemperature.h>
#include "DHT.h"

#define DHTPIN 4
#define DHTTYPE DHT11
#define ONE_WIRE_BUS 5

DHT dht(DHTPIN, DHTTYPE);
OneWire oneWire(ONE_WIRE_BUS);
DallasTemperature ds18b20(&oneWire);
PulseOximeter pox;

uint32_t tsLastReport = 0;

void onBeatDetected() {
  Serial.println("Beat Detected");
}

void setup() {
  Serial.begin(115200);
  delay(2000);

  dht.begin();
  ds18b20.begin();

  if (!pox.begin()) {
    Serial.println("MAX30100 Error");
    while (1);
  }

  pox.setOnBeatDetectedCallback(onBeatDetected);
}

void loop() {
  pox.update();

  if (millis() - tsLastReport > 1000) {
    tsLastReport = millis();

    float heartRate = pox.getHeartRate();
    float SpO2 = pox.getSpO2();

    float roomTemp = dht.readTemperature();
    float humidity = dht.readHumidity();

    ds18b20.requestTemperatures();
    float bodyTemp = ds18b20.getTempCByIndex(0);

    Serial.println("==============================");
    Serial.println(" SMART HEALTH MONITORING DATA ");
    Serial.println("==============================");

    Serial.print("Heart Rate: "); Serial.println(heartRate);
    Serial.print("SpO2: "); Serial.println(SpO2);
    Serial.print("Body Temp: "); Serial.println(bodyTemp);
    Serial.print("Room Temp: "); Serial.println(roomTemp);
    Serial.print("Humidity: "); Serial.println(humidity);

    Serial.println("==============================\n");
  }
}
