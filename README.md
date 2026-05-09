#include <ESP8266WiFi.h>

const char* ap_ssid = "Light_Control";
const char* ap_password = "12345678";

WiFiServer server(80);

#define RELAY1 D1
#define RELAY2 D2
#define RELAY3 D5

void allOff() {
  digitalWrite(RELAY1, HIGH);
  digitalWrite(RELAY2, HIGH);
  digitalWrite(RELAY3, HIGH);
}

void setup() {
  Serial.begin(115200);

  pinMode(RELAY1, OUTPUT);
  pinMode(RELAY2, OUTPUT);
  pinMode(RELAY3, OUTPUT);

  allOff();

  WiFi.mode(WIFI_AP);
  WiFi.softAP(ap_ssid, ap_password);

  Serial.println("Receiver Ready");
  Serial.println(WiFi.softAPIP());

  server.begin();
}

void loop() {
  WiFiClient client = server.available();
  if (!client) return;

  String request = client.readStringUntil('\r');
  Serial.println(request);

  allOff();

  if (request.indexOf("GET /1") >= 0) {
    digitalWrite(RELAY1, LOW);
    Serial.println("Relay 1 ON");
  }
  else if (request.indexOf("GET /2") >= 0) {
    digitalWrite(RELAY2, LOW);
    Serial.println("Relay 2 ON");
  }
  else if (request.indexOf("GET /3") >= 0) {
    digitalWrite(RELAY3, LOW);
    Serial.println("Relay 3 ON");
  }

  client.println("HTTP/1.1 200 OK");
  client.println("Content-Type: text/plain");
  client.println("Connection: close");
  client.println();
  client.println("OK");

  client.stop();
}
