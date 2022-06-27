# Latch boolean simulation

[Source](https://github.com/solitontech/labview-ui-testing/tree/main/src/example/Latch%20boolean%20simulation)

**Target Front Panel**

![image](https://user-images.githubusercontent.com/103982909/175918890-b5cc5a8e-e2bf-4573-9454-a6d10d72687c.png)

**Testcase**

![image](https://user-images.githubusercontent.com/103982909/175919215-d6059241-a863-4357-b7ff-e9973a69b6af.png)

**Testcase steps:**

**Step 1 => Define test**

![image](https://user-images.githubusercontent.com/103982909/175919369-4a147908-138a-41ea-a46b-f1d07def1924.png)

Initially define the test that we are going to perform, so that all the
other test in the block diagram will become part of the defined test. <br>

- In this example, test is defined as "Latch Boolean Click Test". <br>

**Step 2 => SETUP**

![image](https://user-images.githubusercontent.com/103982909/175919486-b094f988-9c08-4ca2-9450-3d6f85005a35.png)

Setup is a stage where we define in which VI we are going to run the test and the VI should be kept in the memory. <br>

- In this example, Static reference of the VI is given.<br>

**Step 3 => FP Methods**

![image](https://user-images.githubusercontent.com/103982909/175919803-082dd09a-51ac-42fc-9261-26f4fdbe76f8.png)

To test certain VI, it should be in a running state or the front panel should be open(sometimes frontmost), hence in this step, the VI is set in desired state.<br>

- In this example, the VI should be in a running state and the front panel should be open. <br>

**Step 4 => Set Values**

![image](https://user-images.githubusercontent.com/103982909/175920009-cee4b1cf-c40c-4239-af9e-2ee2f50e2b19.png)

Values to the controls are set in this step.<br>

- In this example, Keyboard simulation is used to set values to the boolean. This is done because the boolean has a latch mechanical action. <br>

**Step 5 => Assert Values**

![image](https://user-images.githubusercontent.com/103982909/175920196-f04a87d1-a530-4d66-a83e-45b1dd76059c.png)

Values are asserted, to check if the desired values are obtained or not. <br>

- In this example, the string indicator is asserted to check if the desired values are obtained, else it fails the testcase.<br>

**Step 6 => Stop/End the VI**

![image](https://user-images.githubusercontent.com/103982909/175920378-9869aa14-f9ce-4bc6-aca0-ef61af61b940.png)

The target VI should be stopped and all the references should be closed at the end of the test.<br>

- In this example, the VI is stopped by setting true to the stop boolean in the VI.<br>


# Numeric Control Value Coercion

[Source](https://github.com/solitontech/labview-ui-testing/tree/main/src/example/Numeric%20Ctl%20coercion)

**Target Front Panel**

![image](https://user-images.githubusercontent.com/103982909/175933876-0593a97b-f00b-45a6-b3c3-a26072672ef8.png)

**Testcase**

![image](https://user-images.githubusercontent.com/103982909/175934044-a14152d8-2908-4804-9d90-ee6a212bece9.png)

**Testcase steps:**

**Step 1 => Define test**

![image](https://user-images.githubusercontent.com/103982909/175934133-4c315e5b-3cef-49ac-9039-5f5dec11d488.png)

Initially define the test that we are going to perform, so that all the
other test in the block diagram will become part of the defined test. <br>

- In this example, test is defined as "Numeric value coercion test". <br>

**Step 2 => SETUP**

![image](https://user-images.githubusercontent.com/103982909/175934272-14d5a1e9-38b2-41a9-aeeb-a529ca179e72.png)

Setup is a stage where we define in which VI we are going to run the test and the VI should be kept in the memory. <br>

- In this example, Static reference of the VI is given.<br>

**Step 3 => FP Methods**

![image](https://user-images.githubusercontent.com/103982909/175934357-7e88839f-3bf7-47a9-aa79-8f7431408b0b.png)

To test certain VI, it should be in a running state or the front panel should be open(sometimes frontmost), hence in this step, the VI is set in desired state.<br>

- In this example, the VI should be in a running state. <br>

**Step 4 => Set Values**

![image](https://user-images.githubusercontent.com/103982909/175934472-67041a03-4399-463b-8b81-a45d0adea7d4.png)

Values to the controls are set in this step.<br>

- In this example, Keyboard simulation is used to set values to the numeric control. This is done because the coercion of limits will not take place, when we set value programmatically using set value nodes. <br>

**Step 5 => Assert Values**

![image](https://user-images.githubusercontent.com/103982909/175934648-1f8c719b-fae1-4f43-87a0-5d9bd53cf1f0.png)

Values are asserted, to check if the desired values are obtained or not. <br>

- In this example, the numeric control is asserted to check if the desired values are obtained, else it fails the testcase.<br>

**Step 6 => Stop/End the VI**

![image](https://user-images.githubusercontent.com/103982909/175934747-8e963abd-cba1-403a-b5ce-c826bc88a52b.png)

The target VI should be stopped and all the references should be closed at the end of the test.<br>

- In this example, the VI is stopped by setting true to the stop boolean in the VI.<br>


# Assert Timer

[Source](https://github.com/solitontech/labview-ui-testing/tree/main/src/example/Timer)

**Target Front Panel**

![image](https://user-images.githubusercontent.com/103982909/175961023-81a938e4-8c51-4f03-9d47-c74b19f7618d.png)

**Testcase**

![image](https://user-images.githubusercontent.com/103982909/175961436-3ab99636-9aa0-4892-991a-7c7031ff2ea0.png)

**Testcase steps:**

**Step 1 => Define test**

![image](https://user-images.githubusercontent.com/103982909/175961565-9d1783e7-19ec-40da-bc44-ebf789b34043.png)

Initially define the test that we are going to perform, so that all the
other test in the block diagram will become part of the defined test. <br>

- In this example, test is defined as "Timer test". <br>

**Step 2 => SETUP**

![image](https://user-images.githubusercontent.com/103982909/175961684-45c332a8-e93e-4eaa-ba5a-b8c694cd9a32.png)

Setup is a stage where we define in which VI we are going to run the test and the VI should be kept in the memory. <br>

- In this example, Static reference of the VI is given.<br>

**Step 3 => FP Methods**

![image](https://user-images.githubusercontent.com/103982909/175961894-0f595991-c9ef-4065-85a4-9c1c837db2bc.png)

To test certain VI, it should be in a running state or the front panel should be open(sometimes front most), hence in this step, the VI is set in desired state.<br>

- In this example, the VI should be in a running state and the front panel should be the front most. <br>

**Step 4 => Set Values**

![image](https://user-images.githubusercontent.com/103982909/175962323-c117f5c0-ee48-42e1-b0f7-2391f15b793c.png)

Values to the controls are set in this step.<br>

- In this example, Keyboard simulation is used to set values to the boolean(Start). This is done because the boolean has a latch mechanical action. <br>

**Step 5 => Assert Values**

![image](https://user-images.githubusercontent.com/103982909/175962464-433d2b39-2203-4a66-8089-7e8085473987.png)

Values are asserted, to check if the desired values are obtained or not. <br>

- In this example, the numeric indicator is asserted to check if the desired time values are obtained, else it fails the testcase.<br>

In asserting time value, we can verify if the timer time and the actual time are equal, by measuring time period from start to end.<br>
Example:
![image](https://user-images.githubusercontent.com/103982909/175963342-80aefc21-d556-4d06-9932-eb9d4b4b5f90.png)


**Step 6 => Stop/End the VI**

![image](https://user-images.githubusercontent.com/103982909/175962687-33ecb781-10c9-41ca-8d9f-9f6d7610b251.png)

The target VI should be stopped and all the references should be closed at the end of the test.<br>

- In this example, the VI is stopped by setting true to the stop boolean in the VI.<br>


