# Welcome to the BME-Medical-Robotics-Team-A-Testing wiki!
I created specific test cases for error handling, incorrect inputs and validation of proper output for the system. In total **24** tests cases were created, **19** which were running normally, and **5** test cases which failed or errored during execution. The failed test cases are included in the current code base but not in the documentation, in case anyone wishes to debug the system further, at a later date. 
 
## A list of what every test case does is available here. 

### **TestRST_4DOF_finger_model**
- **testConstructor**: Verifies the correct construction of the 4DOF finger model by checking that the properties `P_ph`, `M_ph`, and `D_ph` are set to `0.05`, and ensuring that `fingerRobotModel` is an instance of `rigidBodyTree` and `ikSolver` is an instance of `generalizedInverseKinematics`.

- **testGetFingerEEPosition**: Tests the `getFingerEEPosition` method by moving the finger to a new position `[0.2, 0.2, 0.2]` and verifying that the end-effector position matches this new position within a specified tolerance (`1e-6`).

- **testGetFingerAngles**: Checks the initialization of joint angles by verifying that the `getFingerAngles` method returns a vector of zeros `[0; 0; 0; 0]`.

- **testMoveFingerToPosition**: Validates the `moveFingerToPosition` method by moving the finger to the position `[0.1, 0.05, 0]` and ensuring that the end-effector position matches this target position within a specified tolerance (`1e-6`).

- **testInvalidMoveFingerToPosition**: Ensures proper error handling for invalid positions by attempting to move the finger to an invalid position `[0.9, 0.9, 5]`. The test verifies that an error with the identifier `MATLAB:invalidPosition` is thrown.

- **testMoveFingerToPositionNonConvergence**: Simulates non-convergence scenarios by attempting to move the finger to an invalid position `[0.9, 0.9, 5]` with the maximum iterations set to 100. The test verifies that the inverse kinematics solver reaches the maximum iterations, confirming non-convergence.

### **TestForwardKinematics**
-  **testGetForwardTransformationMatrixWithDifferentAngles**: 
Verifies the function `get_forward_transformation_matrix` with different angles, ensuring the output is a 4x4 matrix and the last row is `[0, 0, 0, 1]`.

- **testForwardKinematicsFuncWithZeroAngles**: Tests the `forward_kinematics_func` function with zero joint angles. It checks that the function returns a 3x1 position vector and verifies that the end-effector position is `[L1+L2+L3; 0; 0]` when all angles are zero.

- **testForwardKinematicsFuncWithNonZeroAngles**: Checks the `forward_kinematics_func` function with non-zero joint angles, ensuring the function returns a 3x1 position vector. The test calculates the expected end-effector position for given angles and link lengths, verifying that the function's output matches this expected position within a specified tolerance (`1e-6`).
  
  ### **tests_MQTT_finger_sender**
- **testSendDataWithInvalidEndEffectorPosition**: This test verifies the `sendData` method's ability to handle invalid `endEffectorPosition` input. It checks if an appropriate error is thrown and that the error identifier contains `MATLAB:invalidType`.

- **testSendDataBatch**: This test validates the `sendDataBatch` method by adding a valid set of data to the batch and ensuring that calling `sendDataBatch` does not produce any warnings.

- **testConstructor**: This test checks the constructor of the `MQTT_finger_sender` class. It verifies that the properties `clientID`, `brokerAddresses_OverUnTCP`, `port_OverUnTCP`, `topic`, `mqClient`, and `dataBatch` are correctly initialized.

- **testSendDataWithInvalidJointAngles**: This test ensures that the `sendData` method handles invalid `jointAngles` input properly. It verifies that the method can accept invalid input without causing unexpected behavior, assuming `sendData` is void and does not return an output.

- **testAddToDataBatchWithInvalidEndEffectorPosition**: This test verifies that the `addToDataBatch` method handles invalid `endEffectorPosition` input by checking if it throws the expected `MATLAB:invalidType` error.

- **testAddToDataBatchWithInvalidJointAngles**: This test ensures that the `addToDataBatch` method handles invalid `jointAngles` input correctly by verifying that it throws the expected `MATLAB:invalidType` error.

### **custom_objective_funcTest_renamed**
  - **Test 1: Zero Desired Position**:
    - An input is given for a zero desired position (`x_des = L1 + L2 + L3`, `y_des = 0`, `z_des = 0`) and zero effective angle (`theta_eff = 0`). The expected output is a zero error vector.
    - Checking to verify if the output error has the correct size (`[3, 1]`) and is equal to the expected zero error within a tolerance of `1e-6`.


  - **Test 2: Non-Zero Desired Position**:
    - An input is set for a non-zero desired position (`x_des = 2`, `y_des = 1`, `z_des = 0`) and a zero effective angle (`theta_eff = 0`).
    - Here the expected output is a on-zero error vector.
    - To verify the result if correct we check that the output error is not equal to the expected zero error vector.


### TestAnalyticalandNumericalSolver
- **Analytical Solver**:
 Evaluates the analytical inverse kinematics solver's performance and defines input parameters to call the GUI-based analytical solver to compute joint angles for a given target end effector position.

- **Numerical Solver**:
  Used to assess the numerical inverse kinematics solver's accuracy by initializing the `RST_4DOF_finger_model` with specified finger segment lengths and call the numerical solver to move the finger to the target position and then, retrieve the end effector position and joint angles.

*Here, it should be noted that this isn't an actual numerical solver that Nikos has implemented in the RST_4DOF function, but an iterative one, and the naming of the solver. The numerical name of the function, was kept in order to avoid unnecessary changes in the code, but the clarification is important in this report to avoid any confusion.* 

- **Analytical Solver Results**:
  - Analyze the joint angles computed by the analytical solver.
  - Print the calculated values of `theta1`, `theta2`, `theta3`, and `theta4` in radians.

- **Numerical Solver Results**:
  - Examines the performance of the numerical solver.
  - Prints the end effector position and joint angles obtained from the numerical solver.
  - Needs around 50 iterations for the solver to produce accurate results.


