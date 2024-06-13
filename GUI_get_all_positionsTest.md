### Overview
The `GUI_get_all_positionsTest` class is a set of unit tests designed to validate the `GUI_get_all_positions` function.  Using MATLAB a series of tests were created to ensure the correct response of the function to various input scenarios.

### Methods
#### Test Methods

##### testGUI_get_all_positions(testCase)
**Description:** Verifies that the `GUI_get_all_positions` function returns correct 3x1 real vectors for valid lengths and angles inputs.

**Implementation:**

```matlab
function testGUI_get_all_positions(testCase)
  % Define lengths and angles for the test
  lengths = [1, 2, 3];
  angles = [pi/4, pi/4, pi/4, pi/4];

  % Call the function to get joint positions
  [MCP_aa_fe_position, PIP_position, DIP_position, eff_position] = GUI_get_all_positions(lengths, angles);

  % Verify the size and real number properties of the outputs
  testCase.verifySize(MCP_aa_fe_position, [3, 1]);
  testCase.verifyTrue(isreal(MCP_aa_fe_position));

  testCase.verifySize(PIP_position, [3, 1]);
  testCase.verifyTrue(isreal(PIP_position));

  testCase.verifySize(DIP_position, [3, 1]);
  testCase.verifyTrue(isreal(DIP_position));

  testCase.verifySize(eff_position, [3, 1]);
  testCase.verifyTrue(isreal(eff_position));
end
```

**Details:**
- Defines valid lengths and angles for the test.
- Calls `GUI_get_all_positions` to obtain joint positions.
- Uses `testCase` methods to verify that:
    - Each output position is a 3x1 vector.
    - Each output position contains only real numbers.

##### testInvalidLengthsInput(testCase)
**Description:** Checks if the `GUI_get_all_positions` function handles invalid lengths input like an empty array.

**Implementation:**

```matlab
function testInvalidLengthsInput(testCase)
  % Define empty array for lengths (invalid input)
  lengths = [];
  angles = [pi/4, pi/4, pi/4, pi/4];

  % Verify the function throws an error for invalid lengths
  testCase.verifyError(@() GUI_get_all_positions(lengths, angles), 'MATLAB:badsubscript');
end
```

**Details:**
- Defines an empty array for lengths (invalid input).
- Uses `testCase.verifyError` to ensure the function throws a 'MATLAB:badsubscript' error for this input.
- This verifies that the function handles incorrect indexing or subscript usage within the code.
- In this case, it ensures that the function behaves as expected when given invalid subscript inputs,

##### testInvalidAnglesInput(testCase)
**Description:** Checks if the `GUI_get_all_positions` function handles invalid angles input like an incorrect size array.

**Implementation:**

```matlab
function testInvalidAnglesInput(testCase)
  % Define valid lengths and invalid angles (incorrect size)
  lengths = [1, 2, 3];
  angles = [pi/4, pi/4];  % Incorrect size

  % Verify the function throws an error for invalid angles
  testCase.verifyError(@() GUI_get_all_positions(lengths, angles), 'MATLAB:badsubscript');
end
```

**Details:**
- Defines valid lengths and an array of incorrect size for angles (invalid input).
- Uses `testCase.verifyError` to ensure the function throws a 'MATLAB:badsubscript' error for this input.
- The `testCase.verifyError` method allows you to check if a specific error is thrown when executing a part of your code within the test.
