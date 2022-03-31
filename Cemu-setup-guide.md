Setting up Mouse2Joystick for use with Cemu is quite simple.

Note: You must use Cemu 1.26.0 or higher, as this program relies on you being able to bind multiple controllers to one emulated controller.

0. Install ViGEmBus: https://vigem.org/projects/ViGEm/How-to-Install/

1. Download the latest release of M2J: https://github.com/memethyl/Mouse2Joystick/releases

2. Extract the ZIP to its own folder

3. Run Mouse2Joystick.exe

4. Open Cemu and go to Options -> Input settings

5. If the input settings aren't already cleared, hit "-" until all the controllers are gone.

6. Hit "+", set the input API to XInput, and set the controller to the virtual controller. (probably "Controller 1")

7. Hit "Add". If you've selected the right controller, the right stick will move when the mouse moves.

**IMPORTANT:**
- Do NOT change any of the binds on this controller. It is unnecessary, slightly annoying to do, and may be confusing.
- Do NOT hit "Clear" or you'll have to do this again from step 4.

8. Hit "+", set the input API to Keyboard, and set the controller to your keyboard.

All of the binds will be greyed out. Don't touch any of them yet, that will be covered shortly.

9. To bind the mouse buttons, go back to M2J and look at the left column. Each mouse button has a dropdown containing all of the controller buttons.

10. To bind the keyboard keys, go back to Cemu's input settings, and make sure the "Keyboard" controller is selected. Change these binds as you see fit, but keep in mind:
- Binds are greyed out when they aren't "owned" by that controller.
- When you change a grey bind, it will clear that bind on the controller that previously owned it.
- This means that you should not touch any binds that you're using on the mouse, as mentioned above.
- To reset the virtual controller's binds, simply repeat steps 4 to 10.

__You have now set up the basic controls.__

Other settings of interest:
- X/Y Resistance: Use these in combination with Cemu's deadzone to fine-tune the virtual joystick.
  - (for best results, crank in-game sensitivity all the way up)
- Hide Mouse: Hides the cursor while Cemu is the foreground window.
- Lock Mouse: Forces the cursor to stay in the middle of the screen while Cemu is the foreground window.
  - (remember: Alt+Tab to switch windows)
- Disable Mouse Clicks: Blocks all mouse clicks in Cemu's window. Use this to keep the mouse from "touching" the virtual GamePad.
- Textbox: Name of the target process for mouse hijacking. This is set to "Cemu.exe" by default, so you don't have to change this unless you want to use M2J with another program.