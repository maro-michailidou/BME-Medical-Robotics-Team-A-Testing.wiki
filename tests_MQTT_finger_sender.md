### Overview
The `tests_MQTT_finger_sender` class is a set of unit tests designed to validate functionalities of the `MQTT_finger_sender` class. 

### Test Methods

##### testSendDataWithInvalidEndEffectorPosition(testCase)

**Description:** Verifies that `sendData` throws an error for an invalid `endEffectorPosition` input like NaN.

**Implementation:**

```matlab
function testSendDataWithInvalidEndEffectorPosition(testCase)
  % Create an MQTT finger sender object
  sender = MQTT_finger_sender();

  % Define invalid end effector position (NaN) and other inputs
  endEffectorPosition = NaN;
  jointAngles = [pi/4, pi/4, pi/4];
  pauseSeconds = 1;

  % Call sendData with invalid input and expect an error
  try
    sender.sendData(endEffectorPosition, jointAngles, pauseSeconds);
    testCase.fail('Expected an error for invalid endEffectorPosition.');
  catch ex
    % Verify the error is related to data validation (MATLAB:invalidType)
    testCase.verifyNotEmpty(ex.identifier);
    testCase.assertTrue(contains(ex.identifier, 'MATLAB:invalidType'));
  end
end
```

**Details:**
- Creates an `MQTT_finger_sender` object.
- Defines an invalid `endEffectorPosition` such as NaN and other inputs for `sendData`.
- Attempts to call `sendData` and uses a `try-catch` to handle potential errors.
- If no error is thrown, the test fails using `testCase.fail`.
- If an error is thrown, the test verifies that the error identifier is related to a data type validation like`MATLAB:invalidType`.

##### testSendDataBatch(testCase)

**Description:** Verifies that `sendDataBatch` sends a single data point without warnings.

**Implementation:**

```matlab
function testSendDataBatch(testCase)
  % Create an MQTT finger sender object
  sender = MQTT_finger_sender();

  % Define data for a single point
  t = 1;
  endEffectorPosition = [1, 2, 3];
  jointAngles = [pi/4, pi/4, pi/4];

  % Add data to the sender's batch
  sender.addToDataBatch(t, endEffectorPosition, jointAngles);

  % Call sendDataBatch and verify no warnings are generated
  testCase.verifyWarningFree(@() sender.sendDataBatch());
end
```

**Details:**
- Creates an `MQTT_finger_sender` object.
- Defines data for a single time point (`t`, `endEffectorPosition`, `jointAngles`).
- Calls `addToDataBatch` to add the data point to the sender's internal batch.
- Uses `testCase.verifyWarningFree` to ensure no warnings are generated when calling `sendDataBatch`.

##### testConstructor(testCase)

**Description:** Verifies that the constructor initializes class properties correctly.

**Implementation:**

```matlab
function testConstructor(testCase)
  % Create an MQTT finger sender object
  sender = MQTT_finger_sender();

  % Verify the values of various class properties
  testCase.verifyEqual(sender.clientID, "BME_TEAM_A");
  testCase.verifyEqual(sender.brokerAddresses_OverUnTCP, [...
      "tcp://broker.hivemq.com", "tcp://mqtt3.thingspeak.com", ...
      "tcp://mqtt.flespi.io"]);
  testCase.verifyEqual(sender.port_OverUnTCP, 1883);
  testCase.verifyEqual(sender.topic, "BME12_finger_configuration");
  testCase.verifyNotEmpty(sender.mqClient);  % Non-empty client object
  testCase.verifyNotEmpty(sender.dataBatch);  % Non-empty data batch
end
```

**Details:**
- Creates an `MQTT_finger_sender` object.
- Uses `testCase` methods to verify the values of various properties like:
    - `clientID`
    - `brokerAddresses_OverUnTCP` (list of broker addresses)
    - `port_OverUnTCP` (port number)
    - `topic` (MQTT topic)
    - `mqClient` (non-empty MQTT client object)
    - `dataBatch` (non-empty data batch)

##### testSendDataWithInvalidJointAngles(testCase)

**Description:** Verifies that `sendData` handles invalid `jointAngles` input string without throwing an error. 
 
