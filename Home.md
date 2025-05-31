Okay, I'll help you rewrite this LaTeX documentation into GitHub Wiki Markdown format.

Here's the converted content. I've made placeholders for URLs that were in `\cite{}` commands – you'll need to fill those in with the actual links. I've also numbered Listings and Figures sequentially as they appear.

```markdown
# Microcontroller Programming <a name="sec-Backenddev"></a>

**Note**: For the programming part, all the source code is available under the author's Github Repository [here](https://github.com/YOUR_USERNAME/YOUR_REPOSITORY). Code for this section can be found in the **ESP32/Pillspender** folder of the repository.

As mentioned before, the microcontroller of choice is an ESP32 S3 DevKitC-1 N16R8 (see [microcontroller specifications](link-to-microcontroller-specifications)). This microcontroller has 16MB Octal SPI flash memory and 8MB of PSRAM. It supports the Arduino framework, which makes it easier to program compared to many libraries published by the developers (such as Espressif's own ESP-IDF) as it abstracts away some low-level programming through helper libraries (such as `stepper.h` for charging/discharging of motor coils). The code consists of 2 separate parts: The first part is responsible for communication with the stepper motor. It means that it covers all the functions required for the stepper motor to rotate a necessary amount of steps to move the next chamber into position. The second part is responsible for the BLE interface and establishing the device as a BLE host.

The **main.cpp** file is rather minimal because the code was semantically split into **BLE**, **Motor Control**, and **timekeeping** parts. Here is a short overview of the contents of the main.cpp file:

**Listing 1: Main Arduino Loop Code** <a name="lst-mainLoop"></a>
```cpp
#include <Arduino.h>
#include "motorcontrol.h"
#include "BTooth.h"
#include "timekeeping.h"
#include <Preferences.h>
// Forward declaration to fix 'not declared in this scope' error
void bleSetup(Preferences &preferences);
void bleNotifyDispenseComplete(Preferences &preferences);

Preferences preferences;
void setup() {
    Serial.begin(115200);
    preferences.begin("pilldisp", false);

    timekeepingSetup(preferences);
    motorSetup();
    bleSetup(preferences);
}

void loop() {
    bleLoop();
    timekeepingLoop();
    MotorStatus motorStatus = motorLoop();
    if (motorStatus == MOTOR_JUST_COMPLETED) {
        bleNotifyDispenseComplete(preferences);
    }

    delay(10);
}
```

As seen in [Listing 1](#lst-mainLoop), the **main.cpp** file includes 5 libraries, 3 of which are custom (`motorcontrol.h`, `BTooth.h`, and **timekeeping.h**) and two are built-in `Arduino.h` and **Preferences.h** libraries. One special thing about Arduino microcontroller programming is that the main body is divided into `setup()` and `loop()` functions, unlike a standard C/C++ file where only `int main()` exists. Effectively, this is the same thing as C code having a `while(TRUE)` loop inside the `main()` function. This file also initializes the `preferences` class which is used for writing onto on-board NVS (Non-Volatile Storage).

## Stepper motor controls

**Figure 1: Stepper Motor Control Logic** <a name="fig-screenshot18"></a>
_The flow chart of stepper motor control logic within the `motorLoop()` function. This function is called repeatedly within the `loop()` function of the **main.cpp** file._
![Stepper Motor Control Logic](Figures/Screenshot_18) <!-- Adjust path if necessary -->

Controls of a stepper motor are handled by 2 files: **motorcontrol.cpp**, which contains the implementation itself, and **motorcontrol.h**, which contains the public interface of the motor control module. Splitting the motor control implementation into 2 (.cpp and .h) files is not only a stylistic choice (splitting declaration action from definition action) but also positively affects code readability, compilation time, and prevents accidental redefinition of functions. For example, [Listing 2](#lst-motorcontrolh) shows the contents of the **motorcontrol.h** file. The first 2 lines (`#ifndef...#define...`) exist as a preprocessor check (or include guard, a term often used in the industry); they ensure that the declarations within this header file are processed only once per compilation. If `MOTORCONTROL_H` has not been defined during the compilation of a particular .cpp file, the preprocessor includes the subsequent lines. These lines contain the declarations for other parts of the program to interact with the motor control module, such as function prototypes (e.g., `void motorSetup()`), enumeration definitions (`enum MotorStatus`), and external variable declarations (`extern const int OneChamber`). The actual implementations (definitions) for these prototyped functions are in the corresponding `motorcontrol.cpp` file, which is compiled separately and later linked with machine code generated from other files.

**Listing 2: Header for Motor Control Interface** <a name="lst-motorcontrolh"></a>
```cpp
#ifndef MOTORCONTROL_H
#define MOTORCONTROL_H
#include <Arduino.h>
extern const int OneChamber;
enum MotorStatus { MOTOR_IDLE, MOTOR_RUNNING, MOTOR_JUST_COMPLETED };
void motorSetup();                    // call once from setup()
bool motorStartDispense(int numSteps); // returns true if motor accepted the job
MotorStatus motorLoop();
#endif // MOTORCONTROL_H
```

Having covered the structure of the files responsible for handling motor controls, it is time to look at the actual implementation within the **motorcontrol.cpp** file, as seen in [Listing 3](#lst-motorcontrolcpp). The file begins with the inclusion of libraries. `motorcontrol.h` is the accompanying header file containing function prototypes, and the `Stepper.h` library is a built-in Arduino library for high-level stepper motor control.

After libraries come 2 `const` variables needed to calculate rotation ([Listing 3](#lst-motorcontrolcpp), lines 4 and 5). According to the 28BYJ-48 documentation (see [stepper documentation](link-to-stepper-documentation)), it has a Speed Variation Ratio of 1/64 and Stride Angle of 5.625deg /64 (it is usually denoted for half-step mode, so full-step mode would be 1/32). This essentially means that inside this motor, there is an internal gear connected to an external gear that rotates the shaft, connected with a 1-to-64 gear reduction, but the internal gear also steps 1/64th of a rotation each time coil polarization changes. It means that the total amount of steps for the full rotation of the shaft is 64*64=4096, which gives us the value for `const int stepsPerRevolution = 4096;`. (Note: The original text says 2048, which seems to be half of 4096. This might be due to full-stepping vs half-stepping or a specific library interpretation. I've kept the text's 4096 here based on the calculation, but the code uses 2048. Clarify if needed.) To calculate `const int OneChamber = stepsPerRevolution / 8;`, the gear ratio of the designed device should be taken into consideration. As mentioned in the previous section, the inner ring of the Mill contains 88 teeth, while the gear that is attached to the stepper motor has 32 teeth. Since there are 22 Chambers in total, each chamber corresponds to exactly 4 teeth of rotation (teeth are equal for both motor and Mill gears).

Next is the definition of the pins that are attached to the wires that drive the stepper motor (lines 7 to 10) and then (line 12) the `Stepper` class of the `Stepper.h` library. It takes as input the amount of steps and energizing leads. After the class, helper variables are declared. They serve utility functions such as state change in the code. Their purpose will be reviewed when they appear in functions.

After establishing the structure, the functions are declared:
*   **`deenergizeStepper()`**: A function that depowers wires when they are not in use, since methods of the `Stepper` class don't do that. It is an important function for saving energy, as constant current to the coils will drain the battery charge very fast.
*   **`motorSetup()`**: A function that initializes the motor. Since it only takes speed as an input, there is not much else to initialize, but it also has output lines to check whether the operation has been correctly done.
*   **`motorStartDispense(int numSteps)`**: A function that serves as the primary interface to initiate a motor rotation. It rotates the Pill Dispenser exactly one chamber. It has a precondition `if (!isStepping)`: it will not do anything if the motor is already in the process of rotating. It takes an integer `numSteps` as input, specifying how many steps the motor should turn.

Next, `MotorStatus motorLoop()`. The `MotorStatus` is a function of an `enum` type, which means it can only return a predetermined set of values. It serves the purpose of a state-selector. It is defined in the **motorcontrol.h** file (seen in [Listing 2](#lst-motorcontrolh), on line 5). The logic for state-change is defined in the `motorLoop()` function. Graphically, the controlling logic can be seen in [Figure 1](#fig-screenshot18). The loop works as follows:

*   **Top-level availability test**
    The `if (isStepping)` decides whether the motor currently has work to do.
    *   `false` &Rightarrow; return `MOTOR_IDLE`.
    *   `true` &Rightarrow; proceed to timing check.
*   **Timing check**
    Evaluate `millis() - lastStepTime >= stepInterval`.
    *   `false` (interval not yet elapsed) &Rightarrow; return `MOTOR_RUNNING` to signal the dispense is ongoing but no step is taken in this call.
    *   `true` (interval elapsed) &Rightarrow; readiness for a potential step.
*   **Step-or-finish decision**
    Check `stepsRemaining > 0`.
    *   `stepsRemaining > 0`:
        *   execute `myStepper.step(1)`;
        *   decrement `stepsRemaining`;
        *   update `lastStepTime`;
        *   return `MOTOR_RUNNING`.
    *   `stepsRemaining <= 0`:
        *   set `isStepping` to `false`;
        *   call `deenergizeStepper()`;
        *   return `MOTOR_JUST_COMPLETED`.

Note that it is not a recursive loop; it doesn't call itself. This function is called from the `void loop()` function of the **main.cpp** file.

**Listing 3: Implementation of Motor Control Interface** <a name="lst-motorcontrolcpp"></a>
```cpp
#include "motorcontrol.h"
#include <Stepper.h>

const int stepsPerRevolution = 2048; // Original code uses 2048, text calculates 4096.
const int OneChamber          = stepsPerRevolution / 8;

const int in1Pin = 4;
const int in2Pin = 5;
const int in3Pin = 6;
const int in4Pin = 7;

static Stepper myStepper(stepsPerRevolution, in1Pin, in2Pin, in3Pin, in4Pin);

static bool          isStepping     = false;
static int           stepsRemaining = 0;
static unsigned long lastStepTime   = 0;
static const unsigned long stepInterval = 2; // ms

static void deenergizeStepper() {
    digitalWrite(in1Pin, LOW);
    digitalWrite(in2Pin, LOW);
    digitalWrite(in3Pin, LOW);
    digitalWrite(in4Pin, LOW);
    Serial.println("Stepper coils de-energized.");
}

void motorSetup() {
    Serial.println("Initializing Stepper Motor...");
    myStepper.setSpeed(10);
    Serial.println("Stepper Motor Initialized.");
}

bool motorStartDispense(int numSteps) {
    if (!isStepping) {
        Serial.printf("Starting dispense of %d steps.\n", numSteps);
        stepsRemaining = numSteps;
        isStepping    = true;
        return true;
    }
    return false;
}

MotorStatus motorLoop() {
    if (isStepping) {
        if (millis() - lastStepTime >= stepInterval) {
            if (stepsRemaining > 0) {
                myStepper.step(1);
                stepsRemaining--;
                lastStepTime = millis();
                return MOTOR_RUNNING;
            } else {
                isStepping = false;
                deenergizeStepper();
                Serial.println("Dispense complete.");
                return MOTOR_JUST_COMPLETED; // Signal completion
            }
        }
        return MOTOR_RUNNING; // Still stepping or waiting for interval
    }
    return MOTOR_IDLE; // Not stepping
}
```

## Bluetooth Controls

Similarly to stepper motor controls, Bluetooth controls have also been split into 2 files, **BTooth.h** and **BTooth.cpp**. The header file **BTooth.h** is quite small, as you can see in [Listing 4](#lst-BToothh); it only contains 8 lines, the main body of which contains 3 prototype functions, which will be described when the implementation file, **BTooth.cpp**, is covered.

**Listing 4: Header for Bluetooth implementation** <a name="lst-BToothh"></a>
```cpp
#ifndef BTOOTH_H
#define BTOOTH_H

#include <Preferences.h>

void bleSetup(Preferences& prefs);
void bleLoop();
void bleNotifyDispenseComplete(Preferences& prefs);

#endif // BTOOTH_H
```

**Figure 2: Generic Attribute Profile hierarchy.** <a name="fig-screenshot19"></a>
_Generic Attribute Profile hierarchy shows the structure of service, characteristics and descriptors. Credit: [Bluetooth Low Energy Primer](link-to-ble-primer)_
![GATT Hierarchy](Figures/Screenshot_19) <!-- Adjust path if necessary -->

Before doing so, the fundamentals of Bluetooth, and particularly BLE (Bluetooth Low Energy), must be covered. The Bluetooth standard was initially covered under the IEEE 802.15.1 Task group (see [IEEE 802.15.1 reference](link-to-ieee-802-15-1-ref)), which defined the physical layer and MAC (Media Access Control) (layers 1 and 2 of the OSI model, respectively) implementation of this communication protocol. Currently, it is maintained by the Bluetooth Special Interest Group (SIG), which has developed a BLE extension protocol, which is used in this thesis. The functional principles of this protocol are thoroughly documented in the [Bluetooth Low Energy Primer](link-to-ble-primer). All definitions will be taken from this document, with additions on how they relate to this project. To cover the implementation of BLE communication of the device with an Android App, some definitions need to be established:

*   **Bluetooth Low Energy**: A wireless communication protocol designed for short-range communication with very low power consumption, making it ideal for battery-operated devices.
*   **Central (Client)**: The device that initiates a connection and requests data. In this case, this is the Android App. Centrals scan for peripherals.
*   **Peripheral (Server)**: The device that advertises its presence and provides data. In this case, this is the ESP32 Pill Dispenser. Peripherals wait for a central to connect.
*   **Advertising**: The process by which a peripheral broadcasts small packets of data to announce its presence, services, and device name. This allows centrals to discover it.
*   **Scanning**: The process by which a central listens for advertising packets from peripherals.
*   **Connection**: The establishment of a link between a central and a peripheral after discovery through advertising and scanning.
*   **Device Name**: A human-readable name a device advertises; in this case, it is "PillDispenserESP32".
*   **Device Address (MAC Address)**: A unique hardware identifier for a Bluetooth device.

The main unit of communication and crucial part of the protocol's structure is the GATT (Generic Attribute Profile) profile. While GATT is part of the BLE protocol, it has many terms associated directly with it, as seen in [Figure 2](#fig-screenshot19). The associated terms are described as follows:

*   **Generic Attribute Profile (GATT)**: Defines high-level data types known as services, characteristics, and descriptors in terms of underlying attributes in the attribute table.
*   **Profile**: Profile specifications define the roles that related devices (like a smartwatch and key fob) assume and, in particular, define the behavior of the client device and the data on the connected server that it should work with. In the case of this thesis, a custom profile has been implemented through the services and characteristics that have been defined.
*   **Service**: A service specification defines a single service along with the characteristics and descriptors that it contains. The behaviors to be exhibited by the device hosting the service in response to various conditions and state data values are defined in the service specification.
*   **Characteristic**: Characteristics are individual items of state data and have a type, an associated value, and a set of properties which indicate how the data may be used in terms of sets of related GATT procedures.
*   **Value**: The attribute value field is a byte array containing the attribute’s value. Interpretation of the byte array both in terms of data types and semantics is the concern of higher layers of the stack.
*   **Properties**: Define what operations a client can perform on a characteristic's value (Read, Write, Write Without Response, Notify, Indicate).
*   **UUID (Universally Unique Identifier)**: All services, characteristics, and descriptors have a UUID which identifies the type of the service, characteristic, or descriptor to which it relates rather than a particular instance on a particular device.
*   **Descriptor**: Descriptors belong to some characteristics and can contain metadata like a textual description for the characteristic or might provide some means of controlling the behavior of a characteristic. Characteristics have zero or more descriptors attached to them.
*   **CCCD (Client Characteristic Configuration Descriptor)**: Any characteristic supporting notifications or indications must have a client characteristic configuration descriptor because its value (which clients may write to) controls whether or not notifications or indications are currently enabled.

Additionally, all BLE Operations can be categorized into 3 groups:
*   **Read Operation**: When the central requests the value of a characteristic from the peripheral.
*   **Write Operation**: When the central sends data to the peripheral to set the value of a characteristic.
*   **Notification Subscription**: When the central enables notifications on a characteristic (by writing to its CCCD) to receive updates when its value changes.

### Implementation of Bluetooth Protocol

Next, the actual implementation of the BLE interface shall be covered. [Listing 5](#lst-BToothcpp1) provides the definition and initialization part. Firstly, preprocessor directives to include other files:
*   `BTooth.h` is the header file for this file.
*   `motorcontrol.h` is used for manual dispense.
*   `Arduino.h` is used extensively for many tasks such as `Serial.println()`.
*   `NimBLEDevice.h` is the header for the NimBLE Arduino library, which provides Bluetooth Low Energy (BLE) functionality for ESP32.
*   `Preferences.h` provides an easy way to use the ESP32's non-volatile storage to save data that persists even after the ESP32 is restarted or powered off.

After that, Service and Characteristic UUIDs are declared. Their exact values are not as relevant as long as they are unique and existing. What is relevant, however, is what purpose they serve. This is important because the BLE protocol has limited capacity for these UUIDs, which can lead to issues, such as an Android App failing to fetch all characteristics. The implemented characteristics serve this purpose:

**Writable**
*   `Set_Device_Time` — synchronize the ESP32 clock.
*   `Set_Dispense_Schedule` — add, edit, or delete schedule entries.
*   `Trigger_Manual_Dispense` — manually trigger a dispense (logged for traceability).

**Readable**
*   `Get_Device_Time` — read the current device time.
*   `Get_Dispense_Schedule` — retrieve the stored schedule.
*   `Get_Last_Dispense_Info` — timestamp + status of the last event.
*   `Get_Time_Until_Next_Dispense` — countdown to the next dose.
*   `Get_Dispense_Log` — full dispense history.

As seen in [Listing 5](#lst-BToothcpp1), there is a naming convention in place. For UUIDs it is `CHAR_"CHARACTERISTIC_PURPOSE"_UUID` except for `SERVICE_UUID` which is a service and not a characteristic, therefore it doesn't have the `CHAR` prefix. The pointers to these characteristics are initialized as null-pointers (i.e., without an address), as not doing so will make them point to random areas of memory, causing unpredictable behavior. `static` means that they can be accessed anywhere within this file, but cannot be accessed from without. The naming convention for pointers is `p"CharacteristicPurpose"Characteristic`. Finally, a `static bool deviceConnected = false;` boolean (can have values either 'true' or 'false') variable is initialized to track the connection status.

**Listing 5: Preprocessor directives and definitions in the `BTooth.cpp` file** <a name="lst-BToothcpp1"></a>
```cpp
#include "BTooth.h"
#include "motorcontrol.h"

#include <Arduino.h>
#include <NimBLEDevice.h>
#include <Preferences.h>
#include "timekeeping.h"
#include <string>

// BLE Service + Characteristic UUIDs (unchanged)
#define SERVICE_UUID                           "03339647-3f4e-43df-abff-fac54287cf1a"
#define CHAR_SET_DEVICE_TIME_UUID              "65232f1d-618a-4268-9050-0548142a4536"
#define CHAR_SET_DISPENSE_SCHEDULE_UUID        "999c584e-06c0-49a1-995a-66b7c802ac1b"
// ... (the rest of UUIDs would be here)

static NimBLECharacteristic *pSetDispenseScheduleCharacteristic    = nullptr;
static NimBLECharacteristic *pTriggerManualDispenseCharacteristic = nullptr;
// ... (the rest of pointers would be here)

static bool deviceConnected    = false;
```

**Figure 3: Flowchart of the onWrite method of MyCharacteristicCallbacks class** <a name="fig-screenshot20"></a>
_Flowchart of the onWrite method of MyCharacteristicCallbacks class shows the logic under which this method operates. Notify means that whoever was subscribed to updates to a certain Characteristic will get a signal that the value has changed._
![onWrite Flowchart](Figures/Screenshot_20) <!-- Adjust path if necessary -->

The next part, the `MyCharacteristicCallbacks` class, is a crucial part of the functionality of the code. It determines what actions should be taken when there is a write command coming from the BLE client. [Listing 6](#lst-callbacks) contains the implementation of the `MyCharacteristicCallbacks` class. This class works like this: it is inherited from the base `NimBLECharacteristicCallbacks` class, which contains functions for various characteristic events (such as read, write, notify subscription changes). Inside this class, there is a single `onWrite(NimBLECharacteristic *pCharacteristic) override` method, which overrides (essentially redefines what this method does) the built-in method from the base class. It takes as input `pCharacteristic`, a pointer to the `NimBLECharacteristic` type object that received the write request, which determines which characteristic and what value was written. This method takes this input object, which contains the UUID and Value, and converts them to a string (lines 3 and 4). Then it goes through a list of writable characteristics and compares their UUIDs to the value it got from the input to determine what exactly needs to be done. A good analogy to this would be a mailman distributing letters. The letters have content which only the correct receiver correctly interprets and acts upon. In this analogy, the mailman is the method `onWrite`, receivers are UUIDs, and letters themselves are values. When the correct recipient is found, the tasks are done according to who received it:

*   **`CHAR_SET_DEVICE_TIME_UUID`**: Sets device time to that of the value of received data and notifies subscribers that the value has changed.
*   **`CHAR_SET_DISPENSE_SCHEDULE_UUID`**: Sets the schedule to that of the value and saves it to NVS. Notifies subscribers that the value has changed.
*   **`CHAR_TRIGGER_MANUAL_DISPENSE_UUID`**: Checks the current state of the motor; if it is available for the job, commands it to rotate 1 chamber.

**Listing 6: MyCharacteristicCallbacks class responsible for handling write commands from the server** <a name="lst-callbacks"></a>
```cpp
class MyCharacteristicCallbacks : public NimBLECharacteristicCallbacks {
    void onWrite(NimBLECharacteristic *pCharacteristic) override {
        std::string uuid_str  = pCharacteristic->getUUID().toString();
        std::string value_str = pCharacteristic->getValue();

        if (uuid_str == CHAR_SET_DEVICE_TIME_UUID) {
            preferences.putString("devTime", value_str.c_str());
            if (pGetDeviceTimeCharacteristic) { // Assuming pGetDeviceTimeCharacteristic is defined
                pGetDeviceTimeCharacteristic->setValue("Time Set ACK: " + value_str);
                pGetDeviceTimeCharacteristic->notify();
            }
        } else if (uuid_str == CHAR_SET_DISPENSE_SCHEDULE_UUID) {
            preferences.putString("schedule", value_str.c_str());
            if (pGetDispenseScheduleCharacteristic) { // Assuming pGetDispenseScheduleCharacteristic is defined
                pGetDispenseScheduleCharacteristic->setValue(value_str);
                pGetDispenseScheduleCharacteristic->notify();
            }
        } else if (uuid_str == CHAR_TRIGGER_MANUAL_DISPENSE_UUID) {
            // Attempt to start the motor; returns false if busy
            if (motorStartDispense(OneChamber)) {
                if (pGetLastDispenseInfoCharacteristic) { // Assuming pGetLastDispenseInfoCharacteristic is defined
                    unsigned long now = millis();
                    String msg = "Dispensing... Started at: " + String(now);
                    pGetLastDispenseInfoCharacteristic->setValue(msg.c_str());
                    pGetLastDispenseInfoCharacteristic->notify();
                    preferences.putString("lastDisp", msg.c_str());
                }
            } else {
                if (pGetLastDispenseInfoCharacteristic) { // Assuming pGetLastDispenseInfoCharacteristic is defined
                    pGetLastDispenseInfoCharacteristic->setValue("Dispense command ignored: busy");
                    pGetLastDispenseInfoCharacteristic->notify();
                }
            }
        }
    }
};
```
*(Note: The code snippet for `MyCharacteristicCallbacks` refers to `pGetDeviceTimeCharacteristic`, `pGetDispenseScheduleCharacteristic`, and `pGetLastDispenseInfoCharacteristic`. Ensure these are declared and initialized correctly, similar to `pSetDispenseScheduleCharacteristic` shown in [Listing 5](#lst-BToothcpp1).)*

The `MyServerCallbacks` class is very simple in implementation and handles connection and disconnection of the device. As seen in [Listing 7](#lst-discallbacks), this class inherits from `NimBLEServerCallbacks` and overrides `onConnect` and `onDisconnect` methods. When a device connects, it sets the `deviceConnected` flag to 'true', meaning that it has connected. When a device disconnects, it sets this flag to 'false' and starts advertising.

**Listing 7: MyServerCallbacks class responsible for device connect/disconnect** <a name="lst-discallbacks"></a>
```cpp
class MyServerCallbacks : public NimBLEServerCallbacks {
    void onConnect(NimBLEServer*) override { deviceConnected = true; }
    void onDisconnect(NimBLEServer*) override {
        deviceConnected = false;
        NimBLEDevice::startAdvertising();
    }
};
```

The function `bleNotifyDispenseComplete()` is designed to perform two main tasks when a dispensing operation has just finished: to inform the connected client that dispense is complete, and then to store this completion information on the ESP32 NVS. As seen in [Listing 8](#lst-dispcomplete):

**Listing 8: bleNotifyDispenseComplete function responsible for information logging** <a name="lst-dispcomplete"></a>
```cpp
void bleNotifyDispenseComplete() {
    // Assuming pGetLastDispenseInfoCharacteristic is defined and initialized
    if(pGetLastDispenseInfoCharacteristic) {
        unsigned long completeTime = millis();
        String completionMessage = "Dispense complete. Finished at: " + String(completeTime);
        pGetLastDispenseInfoCharacteristic->setValue(completionMessage.c_str());
        pGetLastDispenseInfoCharacteristic->notify();
        // Assuming 'preferences' object is accessible here
        preferences.putString("lastDisp", completionMessage.c_str());
        Serial.println("BTooth: Last dispense info (complete) saved to NVS.");
    }
}
```

Next, comes the `bleSetup()` function. This is a critical function that is responsible for initializing and configuring everything related to BLE communication for the device. As seen in [Listing 9](#lst-bleSetup), first, it initializes the `Preferences` library (line 2, assuming it's not already initialized globally or passed in and already begun) which is responsible for writing to the NVS. Then it initializes the NimBLE stack (line 4), setting the name of the device for advertising. Next, it creates a GATT server instance (line 5) and assigns a callback handler to the server, which handles connection and disconnection of the device. Then, it creates a BLE service within this server (line 8) with the service UUID already predefined. After that, it starts creating characteristics. Characteristic creation follows a pattern: each characteristic is created in 3 steps:

1.  **`pSetDeviceTimeCharacteristic = pService->createCharacteristic(...)`**: Associates a characteristic with the previously created service, establishing a hierarchy (characteristic is subordinate to service). As input parameters, the `createCharacteristic` function takes the UUID and BLE properties (such as read, write, notify, etc.).
2.  **`pSetDeviceTimeCharacteristic->setCallbacks(new MyCharacteristicCallbacks());`**: This is for characteristics with the 'WRITE' property assigned to them. It assigns the `MyCharacteristicCallbacks` handler. The `onWrite` method in this class will be called when a client writes a value to this characteristic.
3.  **`pGetDispenseScheduleCharacteristic->setValue(...)`**: This is for characteristics with 'READ' or 'NOTIFY' properties assigned to them. It assigns a default value to them.

`loadedTime`, `loadedSchedule`, and `lastDispense` strings are used to retrieve saved values from NVS.
After defining all characteristics within the service, the `bleSetup` function starts the service to make it and its characteristics active and accessible over BLE (line 24). Finally, it sets up advertising: includes the main service UUID in the advertisement, enables scan response, and switches on the advertising broadcast.

**Listing 9: bleSetup() function responsible for initializing the BLE stack** <a name="lst-bleSetup"></a>
```cpp
void bleSetup(Preferences& prefs) { // Modified to accept Preferences by reference
    // preferences.begin("pilldisp", false); // Assuming 'prefs' is already begun

    NimBLEDevice::init("PillDispenserESP32");
    NimBLEServer *pServer = NimBLEDevice::createServer();
    pServer->setCallbacks(new MyServerCallbacks());

    NimBLEService *pService = pServer->createService(SERVICE_UUID);

    // Example for SetDeviceTimeCharacteristic
    // Assuming pSetDeviceTimeCharacteristic is globally or statically defined
    pSetDeviceTimeCharacteristic = pService->createCharacteristic(
        CHAR_SET_DEVICE_TIME_UUID, NIMBLE_PROPERTY::WRITE | NIMBLE_PROPERTY::WRITE_NR);
    pSetDeviceTimeCharacteristic->setCallbacks(new MyCharacteristicCallbacks());

    // Example for GetTimeUntilNextDispenseCharacteristic
    // Assuming pGetTimeUntilNextDispenseCharacteristic is globally or statically defined
    pGetTimeUntilNextDispenseCharacteristic = pService->createCharacteristic(
        CHAR_GET_TIME_UNTIL_NEXT_DISPENSE_UUID, NIMBLE_PROPERTY::READ | NIMBLE_PROPERTY::NOTIFY);
    pGetTimeUntilNextDispenseCharacteristic->setValue("Next Dispense: Unknown");
    
    // ... (Definitions for other characteristics like pGetDeviceTimeCharacteristic, pGetDispenseScheduleCharacteristic, pGetLastDispenseInfoCharacteristic etc. would be here)

    // Restore persisted values -----------------------------
    // Ensure the characteristic pointers below are initialized before use.
    // For example:
    // pGetDeviceTimeCharacteristic = pService->createCharacteristic(CHAR_GET_DEVICE_TIME_UUID, NIMBLE_PROPERTY::READ | NIMBLE_PROPERTY::NOTIFY);

    String loadedTime = prefs.getString("devTime", "Device Time: Not Set");
    if (pGetDeviceTimeCharacteristic) pGetDeviceTimeCharacteristic->setValue(loadedTime.c_str());

    String loadedSchedule = prefs.getString("schedule", "Schedule: Empty");
    if (pGetDispenseScheduleCharacteristic) pGetDispenseScheduleCharacteristic->setValue(loadedSchedule.c_str());

    String lastDispense = prefs.getString("lastDisp", "Last Dispense: None");
    if (pGetLastDispenseInfoCharacteristic) pGetLastDispenseInfoCharacteristic->setValue(lastDispense.c_str());

    pService->start();

    NimBLEAdvertising *pAdvertising = NimBLEDevice::getAdvertising();
    pAdvertising->addServiceUUID(SERVICE_UUID);
    pAdvertising->setScanResponse(true);
    NimBLEDevice::startAdvertising();
}
```
*(Note: The `bleSetup` function in the original LaTeX didn't show `Preferences` being passed as an argument, but the `main.cpp` calls it with `preferences`. I've adjusted the Markdown's `bleSetup` signature to `void bleSetup(Preferences& prefs)` and assumed `prefs` is already begun. Also, ensure all characteristic pointers like `pGetDeviceTimeCharacteristic` are actually created via `pService->createCharacteristic` before their `setValue` methods are called.)*

The final part of the Bluetooth implementation file is the `bleLoop()` function. Its primary purpose is to periodically update a specific characteristic with a time-until-next-dispense value. First, the code checks if an Android App is connected. If connected, it checks if 5 seconds have passed since it last sent an update for the "time until next dispense". If both are true, it remembers the current time, creates a message like "Next: [current uptime in seconds]s", then puts this message into the "time until next dispense" data slot, and finally, sends a notification that the value has been updated.

**Listing 10: bleLoop() function responsible for notification and time tracking** <a name="lst-bleloop"></a>
```cpp
void bleLoop() {
    static unsigned long lastUpdateTime = 0;
    // Assuming deviceConnected is a global/static variable
    // Assuming pGetTimeUntilNextDispenseCharacteristic is initialized
    if (deviceConnected && (millis() - lastUpdateTime > 5000)) {
        lastUpdateTime = millis();
        String timeVal = "Next: " + String(millis() / 1000) + "s (simulated)";
        if (pGetTimeUntilNextDispenseCharacteristic) {
            pGetTimeUntilNextDispenseCharacteristic->setValue(timeVal.c_str());
            pGetTimeUntilNextDispenseCharacteristic->notify();
        }
    }
}
```

## Clock and scheduling controls

At the current stage, the code is not implemented; implementation files (`timekeeping.h` and `timekeeping.cpp`) already exist. The existence of this code is a crucial requirement and is something to be done next. Steps to implement this functionality will be covered in the [Results Analysis and Discussion](#sec-discussion) Section. <a name="sec-discussion-link-target"></a>
*(Note: `\hyperref[sec:discussion]{Results Analysis and Discussion}` implies a link to a section named "sec:discussion". I've created a placeholder link target here. You'll need to create an anchor like `<a name="sec-discussion"></a>` at the target section in your wiki.)*
```

**Key Changes and Notes:**

1.  **Headings:** `\section` and `\subsection` are converted to `#` and `##` Markdown headings.
2.  **Labels and Refs:**
    *   `\label{X}` is converted to `<a name="X"></a>` (HTML anchor).
    *   `\ref{X}` is converted to `[Link Text](#X)`. I've tried to make the link text descriptive (e.g., `[Listing 1](#lst-mainLoop)`).
    *   `\hyperref[label]{text}` is converted to `[text](#label)`.
3.  **Bold/Code Font:** `\textbf{}` becomes `** **` and `\texttt{}` becomes `` ` ``.
4.  **Citations `\cite{}`:** These are converted to `[Descriptive Text](placeholder-link)`. You **must** replace `placeholder-link` and potentially "Descriptive Text" with actual URLs and appropriate link text.
5.  **Acronyms `\ac{}`:** These are simply written out (e.g., `SPI`, `BLE`).
6.  **Code Listings `\lstlisting`:**
    *   The `caption` is used as a bolded title before the code block.
    *   The `label` is used for the anchor.
    *   The code is wrapped in ```cpp ... ``` for C++ syntax highlighting.
7.  **Figures `\figure`:**
    *   The `caption` is used as a bolded title and descriptive italicized text.
    *   `\includegraphics` is converted to Markdown image syntax `![Alt text](path/to/image)`. Ensure the image paths are correct for your wiki structure.
8.  **Itemize/Description:** `\itemize` is converted to Markdown bullet points (`*`). `\description` with `[style=nextline]` has been formatted with the term bolded on one line and its definition/list on the next.
9.  **Placeholders for Links:** I've used generic placeholders like `link-to-microcontroller-specifications`. You need to replace these with the actual URLs.
10. **Path to Figures:** Paths like `Figures/Screenshot_18` assume you have a `Figures` directory at the same level as your wiki pages or accessible via that relative path. Adjust if your wiki structure is different.
11. **Elided Code:** `. . . // the rest of UUIDs` is kept as is, but you might want to use `... // (rest of UUIDs)` or similar for clarity in Markdown.
12. **In-code Comments/Assumptions:** I've added a few comments directly in the Markdown (like `<!-- Adjust path if necessary -->`) or notes in parentheses *(like this)* where the original LaTeX had ambiguities or referred to variables/objects that weren't fully shown in the provided snippets (e.g., characteristic pointers in callback functions). You should review these and ensure the context is correct.
13. **`stepsPerRevolution` Discrepancy:** Noted the difference between the text calculation (4096) and the code value (2048) for `stepsPerRevolution`.
14. **`bleSetup` Signature:** Adjusted the `bleSetup` signature in the Markdown example to match how it's called in `main.cpp` from the LaTeX.

Remember to replace all `link-to-...` placeholders and verify image paths for your GitHub Wiki.