WIP

#  Getting Started

Follow these steps to get started with the HSB Indicator project:

1. **Clone the Repository**: 
   ```bash
   git clone https://github.com/AndreasRichie/hsb_indicator.git
   cd hsb-indicator
    ```
2. Download and install [Visual Studio Code](https://code.visualstudio.com/). Then follow the wizard to set it up.
   1. To configure VS Code further to make it more comfortable to use, use the (multi-root workspace)[https://code.visualstudio.com/docs/editor/multi-root-workspaces] feature of VS Code to make PlatformIO later be able to find the platformio.ini files for the ESP32 and the RP2040. To do this right click in the workspace tree window an add with the `Add Folder to Workspace...` the ESP32 and the RP2040 folder.

   2. Visual Studio Code Formatter
      1. Open the user settings with strg + shift + P and enter `Open User Settings`. In the Settings change under `Extensions -> C/C++ -> Formatting` the `C_Cpp: Clang_format_fallback Style` to Google instead of Visual Studio.
      2. Add on save formatting under `Text Editor -> Formatting` and tick the box with `Editor: Format On Save`.


3. Under the extensions install PlatformIO. PlatformIO should automatically install the `ESP32` and the `Rasperry Pi RP2040` Platforms, otherwise install them.

here goes all the information on how to setup the project for the very first time, first checkout

comport/usb configuration etc.

submodules and other platformio configurations

work environment setups (code formatting etc.)