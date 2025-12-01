# ESP32-IoT-Monitoreo-INVERNADERO
Sistema de monitoreo ambiental y control de actuadores IoT con ESP32
*
 * ---------------------------------------------------------------------
 * CÓDIGO MAESTRO: CONTROL DE INVERNADERO PARA ESP32 (OPTIMIZADO)
 * ---------------------------------------------------------------------
 * Refactorización: 
 * 1. Funciones auxiliares para control de actuadores.
 * 2. Lectura de temperatura y control automático cada 2 segundos para mejor respuesta.
 * ---------------------------------------------------------------------
 */

#include <Arduino.h> 
#include <WiFi.h>
#include <HTTPClient.h>
#include <OneWire.h>
#include <DallasTemperature.h>
#include <WebServer.h>
#include <Wire.h>               // Librería para I2C (Necesaria para LCD)
#include <LiquidCrystal_I2C.h>  // Librería para LCD I2C

// -------------------- A. CONFIGURACIÓN DE RED Y CLAVES --------------------
// !!! 1. REEMPLAZA ESTOS 2 VALORES CON TUS DATOS DE WIFI !!!
const char* ssid = "Redmi Note 13";     
const char* password = "1234567890";    

// !!! 2. REEMPLAZA ESTOS 3 VALORES CON TUS CLAVES DE THINGSPEAK !!!
const char* TS_WRITE_KEY = "A7EIN1747YRN30DU"; 
const char* TS_READ_KEY = "GRUFF8SD2CHAXXUS";  
const char* TS_CHANNEL_ID = "3177853";        

// -------------------- B. CONFIGURACIÓN DE HARDWARE Y UMBRALES --------------------
#define ONE_WIRE_BUS 15   // DS18B20 DATA Pin
#define MOTOR_PIN 26      // Extractor/Ventilador (Salida PWM)
#define LED_PIN 27        // Relé/Luz/Calor (Salida Digital)

// LCD I2C Config (Comúnmente 0x27 o 0x3F)
#define I2C_ADDR 0x27
const int LCD_COLS = 16;
const int LCD_ROWS = 2;

// Umbrales de Temperatura (Ajustar según necesidad)
const float TEMP_HIGH_THRESHOLD = 30.0; // Apaga la luz si es mayor o igual a 30°C
const float TEMP_LOW_THRESHOLD  = 20.0; // Enciende la luz si es menor o igual a 20°C

// Configuración de PWM para el Motor (Extractor)
#define MOTOR_PWM_CHANNEL 0
#define MOTOR_RESOLUTION 8 
#define MOTOR_FREQUENCY 5000
const int MOTOR_SPEED = 200;    // Velocidad del Extractor (valor de 0 a 255)

// Tiempos de actualización (ms)
const unsigned long TS_INTERVAL = 20000;    // Actualización de ThingSpeak y lectura de comandos (20 segundos)
const unsigned long CYCLE_INTERVAL = 2000;  // Ciclo de lectura de sensor, control auto y LCD (2 segundos)

// -------------------- C. OBJETOS Y ESTADO GLOBAL --------------------
OneWire oneWire(ONE_WIRE_BUS);
DallasTemperature sensors(&oneWire);
WebServer server(80);
LiquidCrystal_I2C lcd(I2C_ADDR, LCD_COLS, LCD_ROWS); // Objeto LCD

String motorState = "OFF"; 
String lightState = "OFF"; 
float currentTemp = -127.00; // Valor de error por defecto

unsigned long lastTSUpdate = 0;
unsigned long lastCycleTime = 0;

// -------------------- D. FUNCIONES DE CONTROL DE ACTUADORES --------------------

// Función centralizada para controlar el motor
void setMotorState(bool on) {
    if (on) {
        if (motorState != "ON") {
            ledcWrite(MOTOR_PWM_CHANNEL, MOTOR_SPEED);
            motorState = "ON";
            Serial.println("Motor: ENCENDIDO.");
        }
    } else {
        if (motorState != "OFF") {
            ledcWrite(MOTOR_PWM_CHANNEL, 0);
            motorState = "OFF";
            Serial.println("Motor: APAGADO.");
        }
    }
}

// Función centralizada para controlar la luz/calefacción
void setLightState(bool on, const char* source) {
    if (on) {
        if (lightState != "ON") {
            digitalWrite(LED_PIN, HIGH);
            lightState = "ON";
            Serial.printf("Luz/Calor: ENCENDIDO (%s)\n", source);
        }
    } else {
        if (lightState != "OFF") {
            digitalWrite(LED_PIN, LOW);
            lightState = "OFF";
            Serial.printf("Luz/Calor: APAGADO (%s)\n", source);
        }
    }
}

// Lógica de control automático de la luz basada en la temperatura
void checkTemperatureAndControlLight() {
    // El control automático solo actúa si tenemos una lectura de temperatura válida
    if (currentTemp > -127.00) {
        if (currentTemp >= TEMP_HIGH_THRESHOLD) {
            // 1. MUY CALIENTE: Apagar luz/calor
            setLightState(false, "AUTO: T_HIGH");
        } else if (currentTemp <= TEMP_LOW_THRESHOLD) {
            // 2. MUY FRÍO: Encender luz/calor
            setLightState(true, "AUTO: T_LOW");
        }
    }
}

float readTemperature() {
    sensors.requestTemperatures(); 
    float tempC = sensors.getTempCByIndex(0);
    
    // Actualiza la variable global solo si la lectura es válida
    if (tempC != DEVICE_DISCONNECTED_C) {
        currentTemp = tempC;
    } else {
        currentTemp = -127.00; // Mantiene el valor de error
    }
    return currentTemp;
}

// -------------------- E. FUNCIONES DE ACTUALIZACIÓN (LCD y ThingSpeak) --------------------

// Actualiza la información mostrada en el LCD I2C
void updateLCD() {
    lcd.clear();
    lcd.setCursor(0, 0);

    if (currentTemp == -127.00) {
        lcd.print("Error Sensor Temp!");
    } else {
        // Fila 1: Temperatura
        // Caracter de grado: (char)223
        lcd.print("Temp: ");
        lcd.print(currentTemp, 1);
        lcd.print((char)223); 
        lcd.print("C");
    }

    // Fila 2: Estado de Actuadores
    lcd.setCursor(0, 1);
    lcd.print("L:");
    lcd.print(lightState == "ON" ? "ON " : "OFF");
    lcd.print(" M:");
    lcd.print(motorState == "ON" ? "ON " : "OFF");
    lcd.print(" | ");
    // Muestra la última parte de la IP local
    String ipStr = WiFi.localIP().toString();
    int lastDot = ipStr.lastIndexOf('.');
    lcd.print(ipStr.substring(lastDot + 1));
}

// Envía la TEMPERATURA (Field 1) y ESTADOS (Fields 3 y 4) a ThingSpeak
void sendStatusAndTempToTS() {
    if (WiFi.status() != WL_CONNECTED) return;
    HTTPClient http;
    String tsUrl = "http://api.thingspeak.com/update";
    tsUrl += "?api_key=" + String(TS_WRITE_KEY);
    
    // Field 1: Temperatura
    tsUrl += "&field1=" + String(currentTemp); 
    // Field 3: Estado del Motor
    tsUrl += "&field3=" + (motorState == "ON" ? "1" : "0"); 
    // Field 4: Estado de la Luz
    tsUrl += "&field4=" + (lightState == "ON" ? "1" : "0"); 
    
    http.begin(tsUrl);
    int httpCode = http.GET();
    Serial.printf("TS Update. Code: %d\n", httpCode);
    http.end();
}

// Lee y ejecuta el COMANDO DE CONTROL (Field 2) desde ThingSpeak
void readAndExecuteTSCommand() {
    if (WiFi.status() != WL_CONNECTED) return;
    HTTPClient http;
    String tsUrl = "http://api.thingspeak.com/channels/" + String(TS_CHANNEL_ID) + "/fields/2/last.txt";
    tsUrl += "?api_key=" + String(TS_READ_KEY);
    http.begin(tsUrl);
    int httpCode = http.GET();
    String cmd = "NONE";
    
    if (httpCode > 0) {
        cmd = http.getString();
        cmd.trim();
        if (cmd.length() > 0 && cmd != "NONE") {
            // Lógica de control remoto del motor y luz
            if (cmd == "MOTOR_ON") {
                setMotorState(true);
            } else if (cmd == "MOTOR_OFF") {
                setMotorState(false);
            } else if (cmd == "LIGHT_ON") {
                setLightState(true, "TS_MANUAL");
            } else if (cmd == "LIGHT_OFF") {
                setLightState(false, "TS_MANUAL");
            }
        }
    }
    http.end();
}

// -------------------- F. WEB SERVER HANDLERS --------------------

// Maneja la solicitud de la interfaz web principal
void handleRoot() {
    String html = R"rawliteral(
<!DOCTYPE html>
<html>
<head>
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <title>Control Invernadero ESP32</title>
    <style>
        body { font-family: Arial, sans-serif; text-align: center; margin: 0; padding: 20px; background-color: #f4f4f9; }
        .container { max-width: 400px; margin: auto; padding: 20px; background: white; border-radius: 12px; box-shadow: 0 4px 8px rgba(0,0,0,0.1); }
        h1 { color: #333; margin-bottom: 20px; }
        .device { margin-bottom: 15px; padding: 15px; border: 1px solid #ddd; border-radius: 10px; background-color: #ffffff; }
        .button-group { display: flex; justify-content: space-around; }
        button { 
            background-color: #1abc9c; /* Teal/Turquesa para ON */
            color: white; 
            padding: 12px 25px; 
            margin: 5px; 
            border: none; 
            border-radius: 8px; 
            cursor: pointer; 
            font-size: 16px; 
            width: 45%; 
            transition: background-color 0.3s, transform 0.1s;
        }
        button:active { transform: scale(0.98); }
        button:hover { background-color: #148f77; }
        .off-btn { background-color: #e74c3c; } /* Rojo para OFF */
        .off-btn:hover { background-color: #c0392b; }
        #temp-display {
            font-size: 36px;
            font-weight: bold;
            color: #2980b9; /* Azul para temperatura */
            margin: 15px 0;
            padding: 15px;
            border: 3px solid #3498db;
            border-radius: 10px;
            background-color: #ecf0f1;
        }
        .status-text {
             font-size: 18px;
             font-weight: bold;
             margin-top: 5px;
             margin-bottom: 10px;
        }
        .auto-mode {
            font-weight: bold;
            color: #f39c12; /* Naranja para Auto */
            margin-top: 10px;
            padding: 8px;
            border: 1px dashed #f39c12;
            border-radius: 6px;
            font-size: 14px;
            background-color: #fefce8;
        }
    </style>
    <script>
        // Función para obtener la temperatura y actualizar la UI
        function updateData() {
            fetch('/status') 
                .then(response => response.json())
                .then(data => {
                    const tempValue = data.temp <= -127.0 ? "Error Sensor" : data.temp + ' °C';
                    document.getElementById('temp-value').innerText = tempValue;
                    
                    // Actualizar estados y colores
                    const motorStatusEl = document.getElementById('motor-status');
                    motorStatusEl.innerText = 'Motor: ' + (data.motor === 'ON' ? 'ENCENDIDO' : 'APAGADO');
                    motorStatusEl.style.color = data.motor === 'ON' ? '#1abc9c' : '#e74c3c';

                    const lightStatusEl = document.getElementById('light-status');
                    lightStatusEl.innerText = 'Luz/Calor: ' + (data.light === 'ON' ? 'ENCENDIDO' : 'APAGADO');
                    lightStatusEl.style.color = data.light === 'ON' ? '#1abc9c' : '#e74c3c';

                    document.getElementById('status-msg').innerText = 'Datos actualizados OK.';
                })
                .catch(error => {
                    console.error('Error al obtener los datos:', error);
                    document.getElementById('status-msg').innerText = 'Error de conexión con ESP32.';
                });
        }

        function sendCommand(path) {
            document.getElementById('status-msg').innerText = 'Enviando comando...';
            fetch(path)
                .then(response => response.text()) 
                .then(data => {
                    document.getElementById('status-msg').innerText = 'Comando ejecutado: ' + data.replace(/_/g, ' ');
                    updateData(); 
                })
                .catch(error => {
                    console.error('Error al enviar el comando:', error);
                    document.getElementById('status-msg').innerText = 'Error al enviar comando.';
                });
        }

        // Llama a la función para obtener datos periódicamente
        window.onload = function() {
            updateData(); // Primera lectura inmediata
            setInterval(updateData, 3000); // Actualiza estado y temperatura cada 3 segundos
        };
    </script>
</head>
<body>
    <div class="container">
        <h1>Control de Invernadero ESP32</h1>
        
        <!-- VISUALIZACIÓN DE TEMPERATURA -->
        <div id="temp-display">
            Temp: <span id="temp-value">Cargando...</span>
        </div>
        
        <!-- Sección de Control del Motor (Pin 26) -->
        <div class="device">
            <h2>Extractor / Motor (Pin 26)</h2>
            <p id="motor-status" class="status-text">Motor: APAGADO</p> 
            <div class="button-group">
                <button onclick="sendCommand('/motor/on')">Encender</button>
                <button class="off-btn" onclick="sendCommand('/motor/off')">Apagar</button>
            </div>
        </div>

        <!-- Sección de Control de la Luz/Relé (Pin 27) -->
        <div class="device">
            <h2>Luz / Calefacción (Pin 27)</h2>
            <p id="light-status" class="status-text">Luz/Calor: APAGADO</p>
            <div class="auto-mode">Control Automático: Umbrales (%.1f°C / %.1f°C)</div>
            
            <div class="button-group">
                <button onclick="sendCommand('/led/on')">Encender (Manual)</button>
                <button class="off-btn" onclick="sendCommand('/led/off')">Apagar (Manual)</button>
            </div>
        </div>
        
        <!-- Mensaje de estado -->
        <p id="status-msg" style="margin-top: 20px; font-weight: bold; color: #2980b9;">Estado: Iniciando.</p>

    </div>
</body>
</html>
)rawliteral";
    // Insertamos los umbrales de temperatura en la interfaz web para referencia
    html.replace("%.1f", String(TEMP_LOW_THRESHOLD));
    html.replace("%.1f", String(TEMP_HIGH_THRESHOLD));
    server.send(200, "text/html", html);
}

// Maneja la solicitud para obtener el estado actual (JSON)
void handleStatus() {
    String json = "{\"temp\":" + String(currentTemp, 2) + 
                  ", \"motor\":\"" + motorState + 
                  "\", \"light\":\"" + lightState + "\"}";
    server.send(200, "application/json", json);
}

// -------------------- G. SETUP --------------------

void setup() {
    Serial.begin(115200);
    
    // 1. Configuración de PINES
    pinMode(LED_PIN, OUTPUT);
    digitalWrite(LED_PIN, LOW); // Luz/Calor inicia apagado

    // 2. Configuración de PWM (Motor)
    ledcSetup(MOTOR_PWM_CHANNEL, MOTOR_FREQUENCY, MOTOR_RESOLUTION);
    ledcAttachPin(MOTOR_PIN, MOTOR_PWM_CHANNEL);
    ledcWrite(MOTOR_PWM_CHANNEL, 0); // Motor inicia apagado
    
    // 3. Inicialización de I2C y LCD
    Wire.begin(); 
    lcd.init();
    lcd.backlight();
    lcd.clear();
    lcd.print("Iniciando...");

    // 4. Inicialización del Sensor
    sensors.begin();
    // No es necesario readTemperature() aquí, se hará en el primer ciclo.

    // 5. Conexión WiFi
    WiFi.begin(ssid, password);
    Serial.print("Conectando a WiFi...");
    lcd.setCursor(0, 1);
    lcd.print("Conectando...");
    
    unsigned long startAttemptTime = millis();
    while (WiFi.status() != WL_CONNECTED && millis() - startAttemptTime < 15000) { 
        delay(500);
        Serial.print(".");
    }

    if (WiFi.status() == WL_CONNECTED) {
        Serial.println(" Conectado!");
        Serial.print("IP Local: http://");
        Serial.println(WiFi.localIP()); 
        lcd.clear();
        lcd.print("WiFi OK!");
        lcd.setCursor(0, 1);
        lcd.print(WiFi.localIP());
        delay(2000); // Muestra la IP por 2 segundos
        server.begin(); 
        
        // Configuración de rutas WebServer
        server.on("/", handleRoot);
        server.on("/status", handleStatus); // Proporciona TEMP, Motor y Luz en JSON
        
        // Rutas de control manual del motor usando la función centralizada
        server.on("/motor/on", []() {
            setMotorState(true);
            server.send(200, "text/plain", "MOTOR_ENCENDIDO_MANUAL");
        });
        server.on("/motor/off", []() {
            setMotorState(false);
            server.send(200, "text/plain", "MOTOR_APAGADO_MANUAL");
        });
        
        // Rutas de control manual de la luz usando la función centralizada
        server.on("/led/on", []() {
            setLightState(true, "WEB_MANUAL");
            server.send(200, "text/plain", "LUZ_ENCENDIDA_MANUAL");
        });
        server.on("/led/off", []() {
            setLightState(false, "WEB_MANUAL");
            server.send(200, "text/plain", "LUZ_APAGADA_MANUAL");
        });

    } else {
        Serial.println(" Falló la conexión WiFi.");
        lcd.clear();
        lcd.print("WiFi Fallo!");
        lcd.setCursor(0, 1);
        lcd.print("Reinicie...");
        delay(5000);
        ESP.restart(); // Reinicia el ESP32
    }
}

// -------------------- H. LOOP PRINCIPAL --------------------

void loop() {
    if (WiFi.status() == WL_CONNECTED) {
        server.handleClient(); // 1. Maneja la aplicación web local
    }

    // 2. CICLO RÁPIDO: Lectura de sensor, Control Automático, Actualización de LCD (cada 2 segundos)
    if (millis() - lastCycleTime >= CYCLE_INTERVAL) {
        lastCycleTime = millis();
        
        readTemperature(); // Lee la temperatura y actualiza currentTemp
        checkTemperatureAndControlLight(); // Aplica lógica AUTO de luz

        updateLCD(); // Actualiza el LCD con los datos más recientes
        
        Serial.printf("Ciclo Rápido: Temp=%.2fC, Luz=%s, Motor=%s\n", currentTemp, lightState.c_str(), motorState.c_str());
    }

    // 3. CICLO LENTO: Actualización de ThingSpeak y Comandos (cada 20 segundos)
    if (millis() - lastTSUpdate >= TS_INTERVAL) {
        lastTSUpdate = millis();
        
        // Los datos de currentTemp, lightState, motorState ya están frescos gracias al ciclo rápido
        if (currentTemp > -127.00) {
            sendStatusAndTempToTS();
            readAndExecuteTSCommand(); 
        } else {
            Serial.println("Error de lectura. Saltando actualización TS.");
        }
    }
}



<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Control IoT ESP32</title>
    <!-- Carga de Tailwind CSS para garantizar estilos -->
    <script src="https://cdn.tailwindcss.com"></script>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;600;700;800&display=swap" rel="stylesheet">
    <style>
        body {
            font-family: 'Inter', sans-serif;
            background-color: #f3f4f6;
        }
        /* Estilo para simular el efecto de touch/click en botones */
        .btn-control:active {
            transform: scale(0.98);
        }
        .status-badge {
            transition: all 0.3s ease;
        }
    </style>
</head>
<body class="min-h-screen p-4 sm:p-8">

    <div id="app" class="max-w-4xl mx-auto">
        <header class="text-center mb-10">
            <h1 class="text-3xl sm:text-4xl font-extrabold text-gray-800">Panel de Control Domótico ESP32</h1>
            <p id="status-info" class="text-sm text-gray-500 mt-2">
                IP: <span id="api-ip">192.168.34.133</span> | Estado: <span id="connection-status" class="font-semibold">Conectando...</span>
            </p>
        </header>

        <!-- Mensajes de Alerta/Estado -->
        <div id="message-box" class="mb-6 p-3 rounded-lg text-center font-medium opacity-0 transition-opacity duration-300" role="alert"></div>

        <!-- Sección de Métricas -->
        <section id="metrics" class="mb-10">
            <h2 class="text-2xl font-bold text-gray-800 mb-5 border-b pb-2">Métricas en Vivo</h2>
            
            <div class="grid grid-cols-1 md:grid-cols-3 gap-6">

                <!-- Tarjeta de Temperatura -->
                <div class="bg-white p-6 rounded-xl shadow-lg border-t-4 border-indigo-500">
                    <p class="text-sm text-gray-500 font-medium">Temperatura DHT22</p>
                    <p class="text-5xl font-extrabold text-indigo-600 mt-1">
                        <span id="temp-value">--</span>
                        <span class="text-2xl font-normal text-gray-500">°C</span>
                    </p>
                    <p class="text-xs mt-3 text-gray-400">Lectura simulada o actual del sensor.</p>
                </div>

                <!-- Tarjeta de Calefacción/Luz -->
                <div class="bg-white p-6 rounded-xl shadow-lg border-t-4 border-red-500">
                    <p class="text-sm text-gray-500 font-medium">Calefacción / Luz (GPIO 27)</p>
                    <p class="text-xl font-bold mt-2">Estado:</p>
                    <div id="led-status-badge" class="status-badge mt-1 py-1 px-3 rounded-full text-white font-bold text-sm inline-block">
                        APAGADO
                    </div>
                </div>

                <!-- Tarjeta de Motor/Extractor -->
                <div class="bg-white p-6 rounded-xl shadow-lg border-t-4 border-green-500">
                    <p class="text-sm text-gray-500 font-medium">Motor / Extractor (GPIO 26)</p>
                    <p class="text-xl font-bold mt-2">Estado:</p>
                    <div id="motor-status-badge" class="status-badge mt-1 py-1 px-3 rounded-full text-white font-bold text-sm inline-block">
                        APAGADO
                    </div>
                </div>

            </div>
        </section>

        <!-- Sección de Controles Manuales -->
        <section id="controls">
            <h2 class="text-2xl font-bold text-gray-800 mb-5 border-b pb-2">Control Manual (Override)</h2>

            <!-- Grupo de Control: Calefacción/Luz -->
            <div class="bg-white p-6 rounded-xl shadow-lg mb-6 border border-red-100">
                <p class="text-lg font-semibold text-red-600 mb-3">Calefacción/Luz (GPIO 27)</p>
                <div class="flex space-x-4">
                    <button onclick="handleControl('LED_PIN', 'ON')" class="btn-control flex-1 py-3 bg-red-600 hover:bg-red-700 text-white font-bold rounded-lg shadow-md transition duration-150">
                        ENCENDER (ON)
                    </button>
                    <button onclick="handleControl('LED_PIN', 'OFF')" class="btn-control flex-1 py-3 bg-gray-500 hover:bg-gray-600 text-white font-bold rounded-lg shadow-md transition duration-150">
                        APAGAR (OFF)
                    </button>
                </div>
            </div>

            <!-- Grupo de Control: Motor/Extractor -->
            <div class="bg-white p-6 rounded-xl shadow-lg border border-green-100">
                <p class="text-lg font-semibold text-green-600 mb-3">Motor/Extractor (GPIO 26)</p>
                <div class="flex space-x-4">
                    <button onclick="handleControl('MOTOR_PIN', 'ON')" class="btn-control flex-1 py-3 bg-green-600 hover:bg-green-700 text-white font-bold rounded-lg shadow-md transition duration-150">
                        ENCENDER (ON)
                    </button>
                    <button onclick="handleControl('MOTOR_PIN', 'OFF')" class="btn-control flex-1 py-3 bg-gray-500 hover:bg-gray-600 text-white font-bold rounded-lg shadow-md transition duration-150">
                        APAGAR (OFF)
                    </button>
                </div>
            </div>

        </section>
    </div>

    <script>
        // Configuración
        const API_IP_ADDRESS = '192.168.4.1'; // ¡REEMPLAZAR con la IP real de tu ESP32!
        const FETCH_INTERVAL = 5000; // 5 segundos
        
        // --- Referencias del DOM ---
        const tempValueEl = document.getElementById('temp-value');
        const ledBadgeEl = document.getElementById('led-status-badge');
        const motorBadgeEl = document.getElementById('motor-status-badge');
        const connectionStatusEl = document.getElementById('connection-status');
        const messageBoxEl = document.getElementById('message-box');
        const apiIpEl = document.getElementById('api-ip');

        // Establecer la IP en la UI
        apiIpEl.textContent = API_IP_ADDRESS;

        // Objeto para simular el estado del ESP32
        let simulatedState = {
            temperature: 25.5,
            led_status: 'OFF',
            motor_status: 'OFF'
        };

        /**
         * Muestra un mensaje en la caja de alerta
         * @param {string} msg - El mensaje a mostrar
         * @param {string} type - 'success' o 'error'
         */
        function showMessage(msg, type = 'info') {
            let bgColor = 'bg-blue-100 text-blue-800';
            if (type === 'success') bgColor = 'bg-green-100 text-green-800';
            if (type === 'error') bgColor = 'bg-red-100 text-red-800';

            messageBoxEl.className = `mb-6 p-3 rounded-lg text-center font-medium transition-opacity duration-300 ${bgColor}`;
            messageBoxEl.textContent = msg;
            messageBoxEl.style.opacity = 1;

            setTimeout(() => {
                messageBoxEl.style.opacity = 0;
            }, 4000);
        }

        /**
         * Actualiza el estado visual de un pin (LED o Motor)
         * @param {HTMLElement} badgeEl - Elemento del badge (ej: ledBadgeEl)
         * @param {string} status - 'ON' o 'OFF'
         * @param {string} onColor - Clase Tailwind para ON
         * @param {string} offColor - Clase Tailwind para OFF
         */
        function updateStatusUI(badgeEl, status, onColor, offColor) {
            badgeEl.textContent = status === 'ON' ? 'ENCENDIDO' : 'APAGADO';
            
            // Reemplaza las clases de color
            badgeEl.className = badgeEl.className.replace(/bg-[\w-]+|text-[\w-]+/g, '').trim();
            badgeEl.classList.add(status === 'ON' ? onColor : offColor);
            badgeEl.classList.add('py-1', 'px-3', 'rounded-full', 'text-white', 'font-bold', 'text-sm', 'inline-block', 'status-badge');
        }

        /**
         * Función que simularía la llamada HTTP real para enviar un comando.
         */
        async function sendControlCommand(pin, action) {
            const endpoint = `http://${API_IP_ADDRESS}/control?pin=${pin}&action=${action}`;
            console.log(`[COMANDO] Enviando: ${endpoint}`);

            try {
                // Descomentar para producción con ESP32 real:
                // await fetch(endpoint, { method: 'POST' });

                // SIMULACIÓN DE ÉXITO: Actualiza el estado local
                if (pin === 'LED_PIN') {
                    simulatedState.led_status = action;
                } else if (pin === 'MOTOR_PIN') {
                    simulatedState.motor_status = action;
                }
                showMessage(`Comando '${action}' enviado a ${pin} (Simulado).`, 'success');
                updateUI(simulatedState); // Actualiza la UI inmediatamente
                return true;

            } catch (error) {
                console.error(`Error al enviar comando a ${pin}:`, error);
                showMessage(`Error de conexión con el ESP32. Revisa la IP y la consola.`, 'error');
                return false;
            }
        }

        /**
         * Función que simularía la llamada HTTP para obtener el estado.
         */
        async function fetchData() {
            const statusEndpoint = `http://${API_IP_ADDRESS}/status`;

            try {
                connectionStatusEl.textContent = 'Conectado';
                connectionStatusEl.classList.remove('text-red-500');
                connectionStatusEl.classList.add('text-green-500');
                
                // Descomentar para producción con ESP32 real:
                // const response = await fetch(statusEndpoint);
                // const data = await response.json();
                // return data;

                // SIMULACIÓN: Simular cambio de temperatura y lógica de control
                simulatedState.temperature += (Math.random() - 0.5) * 0.2;
                simulatedState.temperature = parseFloat(simulatedState.temperature.toFixed(1));

                // Lógica de control local simulada (para reflejar el código del ESP32)
                if (simulatedState.temperature <= 20.0) {
                    simulatedState.led_status = 'ON'; // Encender calentador
                } else if (simulatedState.temperature > 22.0) {
                    simulatedState.led_status = 'OFF'; // Apagar calentador
                }

                if (simulatedState.temperature >= 30.0) {
                    simulatedState.motor_status = 'ON'; // Encender motor
                } else if (simulatedState.temperature < 28.0) {
                    simulatedState.motor_status = 'OFF'; // Apagar motor
                }

                return simulatedState;

            } catch (error) {
                console.error('Error al obtener datos:', error);
                connectionStatusEl.textContent = 'ERROR';
                connectionStatusEl.classList.remove('text-green-500');
                connectionStatusEl.classList.add('text-red-500');
                return null;
            }
        }

        /**
         * Actualiza todos los elementos de la interfaz de usuario.
         * @param {Object} data - Datos de estado del ESP32
         */
        function updateUI(data) {
            if (!data) return;

            tempValueEl.textContent = data.temperature.toFixed(1);
            
            // Actualizar estado de Calefacción/Luz
            updateStatusUI(ledBadgeEl, data.led_status, 'bg-red-500', 'bg-gray-400');

            // Actualizar estado de Motor/Extractor
            updateStatusUI(motorBadgeEl, data.motor_status, 'bg-green-500', 'bg-gray-400');
        }

        /**
         * Manejador de clic para los botones de control.
         */
        function handleControl(pin, action) {
            sendControlCommand(pin, action);
        }

        /**
         * Bucle principal para la obtención periódica de datos.
         */
        async function mainLoop() {
            const data = await fetchData();
            updateUI(data);
        }

        // --- Inicio de la aplicación ---
        window.onload = function() {
            // Carga inicial y bucle periódico
            mainLoop();
            setInterval(mainLoop, FETCH_INTERVAL);
        };
    </script>

</body>
</html>
