## Keyword Automation
## Aim:
To develop a UiPath automation process that simulates keyboard operations such as typing text and pressing shortcut keys using Type Into and Send Hotkey activities.

## Procedure:

Step 1 : Open UiPath Studio.

Create a new process named Ex 9 KeyboardAutomation.

Step 2: Launch the Target Application.

Use the Use Application/Browser activity to open Notepad (or any text editor).

Path: C:\Windows\System32\notepad.exe

Step 3: Simulate Typing Text.

Drag a Type Into activity inside the Use Application/Browser container.

Enter the text:

This is Keyboard Automation using UiPath.

In the Properties panel, enable SimulateType = True (for background typing).

Step 4: Simulate Shortcut Keys.

Add a Send Hotkey activity to perform key combinations such as:

Ctrl + S → to save the file.

Step 5: Add Delay (Optional).

Insert Delay activities between actions to ensure the system has enough time to respond.

Step 6: Save and Run the Workflow.

Execute the process and observe the simulated keystrokes in Notepad.

<img width="1919" height="1075" alt="image" src="https://github.com/user-attachments/assets/016969ed-7f6f-41b5-bdb4-e06bcd80e599" />
<img width="1919" height="1079" alt="image" src="https://github.com/user-attachments/assets/015f6332-867e-4a49-8e8e-c2e3b8db4e1f" />
<img width="1919" height="1079" alt="image" src="https://github.com/user-attachments/assets/9517e4d9-3e69-4c66-b8fc-65856ada3d03" />

## Output:
<img width="1919" height="1079" alt="image" src="https://github.com/user-attachments/assets/97f33d5a-7dd1-44d6-bc3f-8aeb393b4754" />
<img width="1114" height="1079" alt="image" src="https://github.com/user-attachments/assets/ae80e8f6-0255-46ff-8df0-54d8cf4824f9" />

## Result:
The UiPath robot successfully simulates keyboard actions

