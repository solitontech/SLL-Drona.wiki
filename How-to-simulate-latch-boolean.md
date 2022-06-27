# How to simulate latch boolean

### Boolean Helper Front Panel
![image](https://user-images.githubusercontent.com/103982909/175918890-b5cc5a8e-e2bf-4573-9454-a6d10d72687c.png)

### Testcase
![image](https://user-images.githubusercontent.com/103982909/175919215-d6059241-a863-4357-b7ff-e9973a69b6af.png)

### Testcase steps:

 ## Step 1 => Define test
![image](https://user-images.githubusercontent.com/103982909/175919369-4a147908-138a-41ea-a46b-f1d07def1924.png)
 
 Initially define the test that we are going to perform, so that all the
 other test in the block diagram will become part of the defined test. <br>
 * In this example, test is defined as Latch Boolean Click Test. <br>

 ## Step 2 => SETUP 
 ![image](https://user-images.githubusercontent.com/103982909/175919486-b094f988-9c08-4ca2-9450-3d6f85005a35.png)

 Setup is a stage where we define in which VI we are going to run the test and the VI should be kept in the memory. <br>
 * In this example, Static reference of the VI is given.<br>

 ## Step 3 => FP Methods
 ![image](https://user-images.githubusercontent.com/103982909/175919803-082dd09a-51ac-42fc-9261-26f4fdbe76f8.png)

  To test certain VI, it should be in a running state or the front panel should be open(sometimes frontmost), hence in this step, the VI is set in desired state.<br>
  * In this example, the VI should be in a running state and the front panel should be open. <br>

 ## Step 4 => Set Values
 ![image](https://user-images.githubusercontent.com/103982909/175920009-cee4b1cf-c40c-4239-af9e-2ee2f50e2b19.png)

 Values to the controls are set in this step.<br>
 * In this example, Keyboard simulation is used to set values to the boolean. This is done because the boolean has a latch mechanical action. <br>

 ## Step 5 => Assert Values
 ![image](https://user-images.githubusercontent.com/103982909/175920196-f04a87d1-a530-4d66-a83e-45b1dd76059c.png)

 Values are asserted, to check if the desired values are obtained or not. <br>
 * In this example, the string indicator is asserted to check if the desired values are obtained, else it fails the testcase.<br>

  ## Step 6 => Stop/End the VI
  ![image](https://user-images.githubusercontent.com/103982909/175920378-9869aa14-f9ce-4bc6-aca0-ef61af61b940.png)

  The target VI should be stopped and all the references should be closed at the end of the test.<br>
  * In this example, the VI is stopped by setting true to the stop boolean in the VI.<br>
