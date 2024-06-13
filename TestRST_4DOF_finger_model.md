### Overview
The `TestRST_4DOF_finger_model` class is a set of unit tests designed to validate the functionalities of the `RST_4DOF_finger_model` class. 

### Properties
- `fingerModel`: Stores an instance of the `RST_4DOF_finger_model` class created during test setup.

### Methods
#### Setup Method
- `createFingerModel`: This method is called before each test and creates a new `RST_4DOF_finger_model` instance with specific parameters (0.05 for all finger segment lengths and a mass of 100). This instance is stored in the `fingerModel` property for use in subsequent tests.

#### Test Methods

##### testConstructor(testCase)
**Description:** Verifies that the `RST_4DOF_finger_model` constructor initializes properties correctly.

**Implementation:**

```matlab
function testConstructor(testCase)
  % Access properties from the created fingerModel object
  fingerProps = testCase.fingerModel;
  
  % Verify the values of finger segment parameters (P_ph, M_ph, D_ph)
  testCase.verifyEqual(fingerProps.P_ph, 0.05);
  testCase.verifyEqual(fingerProps.M_ph, 0.05);
  testCase.verifyEqual(fingerProps.D_ph, 0.05);
  
  % Verify the class types of fingerRobotModel and ikSolver properties
  testCase.verifyInstanceOf(fingerProps.fingerRobotModel, 'rigidBodyTree');
  testCase.verifyInstanceOf(fingerProps.ikSolver, 'generalizedInverseKinematics');
end
```

**Details:**
- Retrieves the `fingerModel` properties (`P_ph`, `M_ph`, `D_ph`, `fingerRobotModel`, and `ikSolver`).
- Uses `testCase` methods to verify:
    - Finger segment parameter values (`P_ph`, `M_ph`, and `D_ph`) are 0.05 each.
    - `fingerRobotModel` is of class `rigidBodyTree`.
    - `ikSolver` is of class `generalizedInverseKinematics`.

##### testGetFingerEEPosition(testCase)
**Description:** Verifies that the `getFingerEEPosition` method returns the correct end-effector position.

**Implementation:**

```matlab
function testGetFingerEEPosition(testCase)
  % Define a new desired EE position
  newPosition = [0.2, 0.2, 0.2];

  % Move the finger using moveFingerToPosition (assuming it updates internal state)
  testCase.fingerModel.moveFingerToPosition(newPosition, false);

  % Get the EE position using getFingerEEPosition
  actualPosition = testCase.fingerModel.getFingerEEPosition();

  % Verify that the actual position matches the desired position within tolerance
  testCase.verifyEqual(actualPosition, newPosition, 'AbsTol', 1e-6);
end
```

**Details:**
- Defines a new desired EE position.
- Calls `moveFingerToPosition` to move the finger.
- Calls `getFingerEEPosition` to get the current EE position.
- Uses `testCase.verifyEqual` to ensure the retrieved position matches the desired position with a tolerance of 1e-6.

##### testGetFingerAngles(testCase)
**Description:** Verifies that the `getFingerAngles` method returns the zero angles for a newly created finger model.

**Implementation:**

```matlab
function testGetFingerAngles(testCase)
  % Get the finger joint angles using getFingerAngles
  angles = testCase.fingerModel.getFingerAngles();

  % Verify that all angles are zero
  testCase.verifyEqual(angles, zeros(4, 1));
end
```

**Details:**
- Calls `getFingerAngles` to retrieve the current finger joint angles.
- Uses `testCase.verifyEqual` to ensure all angles in the returned vector are zero.

##### testMoveFingerToPosition(testCase)
**Description:** Verifies that the `moveFingerToPosition` method moves the finger to the desired position.

**Implementation:**

```matlab
function testMoveFingerToPosition(testCase)
  % Define a desired position to move the finger
  targetPosition = [0.1, 0.05, 0];

  % Move the finger to the target position using moveFingerToPosition
  testCase.fingerModel.moveFingerToPosition(targetPosition, false);
  ```