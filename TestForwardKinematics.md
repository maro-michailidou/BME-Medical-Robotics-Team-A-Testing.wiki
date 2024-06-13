### Overview
The `TestForwardKinematics` class is a set of unit tests designed to validate two functions:
  - `get_forward_transformation_matrix`
  - `forward_kinematics_func`

### Methods
#### Test Methods

##### testGetForwardTransformationMatrixWithDifferentAngles(testCase)
**Description:** Verifies the output of `get_forward_transformation_matrix` for different input angles.

**Implementation:**

```matlab
function testGetForwardTransformationMatrixWithDifferentAngles(testCase)
  % Call the function to get the transformation matrix
  T_simplify = get_forward_transformation_matrix();

  % Verify the size and last row of the output matrix
  testCase.verifySize(T_simplify, [4, 4]);
  testCase.verifyEqual(T_simplify(4, :), sym([0, 0, 0, 1]));
end
```

**Details:**
- Calls `get_forward_transformation_matrix` without arguments.
- Verifies the output is a 4x4 matrix.
- Ensures the last row is [0, 0, 0, 1] using `testCase.verifyEqual`.

##### testForwardKinematicsFuncWithZeroAngles(testCase)
**Description:** Verifies the output of `forward_kinematics_func` for zero joint angles.

**Implementation:**

```matlab
function testForwardKinematicsFuncWithZeroAngles(testCase)
  % Define zero angles and segment lengths
  angles = [0, 0, 0];
  L1 = 5;
  L2 = 4;
  L3 = 3;
  theta_eff = 0;

  % Call the function to get the end-effector position
  position = forward_kinematics_func(angles, L1, L2, L3, theta_eff);

  % Verify the size of the output vector
  testCase.verifySize(position, [3, 1]);

  % Calculate expected position for zero angles
  expectedPosition = [L1 + L2 + L3; 0; 0];

  % Verify the output matches the expected position with tolerance
  testCase.verifyEqual(position, expectedPosition, 'AbsTol', 1e-6);
end
```

**Details:**
- Defines zero angles and specific segment lengths for the test.
- Calls `forward_kinematics_func` with these inputs.
- Verifies the output is a 3x1 vector.
- Calculates the expected end effector position for zero angles.
- Uses `testCase.verifyEqual` to ensure the actual position matches the expected position within a tolerance of 1e-6.

##### testForwardKinematicsFuncWithNonZeroAngles(testCase)
**Description:** Verifies the output of `forward_kinematics_func` for non-zero joint angles.

**Implementation:**

```matlab
function testForwardKinematicsFuncWithNonZeroAngles(testCase)
  % Define non-zero angles and segment lengths
  angles = [pi/4, pi/4, pi/4];
  L1 = 5;
  L2 = 4;
  L3 = 3;
  theta_eff = pi/2;

  % Call the function to get the end-effector position
  position = forward_kinematics_func(angles, L1, L2, L3, theta_eff);

  % Verify the size of the output vector
  testCase.verifySize(position, [3, 1]);

  % Calculate expected position for non-zero angles (based on manipulator kinematics)
  expectedPosition = [L1*cos(angles(2)) + L2*cos(angles(2) + angles(3)) + L3*cos(theta_eff); 
                      L1*sin(angles(2)) + L2*sin(angles(2) + angles(3)) + L3*sin(theta_eff); 
                      0];

  % Verify the output matches the expected position with tolerance
  testCase.verifyEqual(position, expectedPosition, 'AbsTol', 1e-6);
end
```

**Details:**
- Defines non-zero angles and specific segment lengths for the test.
- Calls `forward_kinematics_func` with these inputs.
- Verifies the output is a 3x1 vector.
- Calculates the expected end-effector position for the given angles using forward kinematics formulas.
