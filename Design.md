# General testing flow
1. Initialize the starting state
2. Simulate the test case
3. Read the output state
4. Assert the output state

# Approaches
1. Unit testing approach -> Everything happens through code
2. UI/tool to record and replay the test

# Stimulus
1. Mouse
    1. Click
    2. Double-click
    3. Drag and drop
2. Keyboard
    1. Type something
    2. Simulate shortcuts (Ctl + v)
3. LabVIEW
    1. Value change
4. Window
    1. Resizing window / maximize / minimize / restore
    2. Close window

# Environments
1. Source code
2. Executable
3. PPL -> Like in InstrumentStudio

# Assertions
1. Property value
2. UI element visibility (not just the visible property, but actually visible in the UI)
3. Window opened/closed

