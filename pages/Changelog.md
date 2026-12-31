This page contains the changelog for Principia.

For versions prior to the source code release, please see [[Old Changelog]].

[toc]

## 202X.XX.XX (upcoming release)
- New object: [[Plastic Ball]]
- Android: Replace more dialogs with Imgui-based dialogs from other platforms
- Add settings to configure border scroll
- Add deleting savestates and multi-select objects from respective in-game dialog
- Make game window resizable by default again
- Fix colored space background being washed out with gamma correction on
- Fix user data directory not being created if parent directories don't exist
- Try to save the session cookie immediately after logging in to the community site
- Multiple improvements to the macOS port, release stable macOS builds alongside other platforms

## 2026.12.18
**[News article](https://principia-web.se/news/37)** - **[Release](https://github.com/Bithack/principia/releases/tag/2026.12.18)**

- Android: Replace a large amount of dialogs with Imgui-based dialogs from other platforms (too many to mention, see [Are we Imgui Yet?](https://principia-web.se/imgui/android) for a full list)
- Add `world:set_bg(id)` LuaScript function
- Make the sandbox menu object list customisable (`menu_objects.txt` in the game's data folder)
- Allow the game's GUI font to scale much larger if needed
- Add more options to the play menu dropdown
- Allow closing Imgui dialogs by tapping outside of them on touchscreens
- Add the Treasure Chest dialog on Android (uses the Imgui dialog)
- Fix `this:prompt` LuaScript function on Android
- Improve the Imgui color selection dialog
- Fix postprocessing framebuffer not adjusting to window resize
- Fix adventure controls overlay not disappearing
- Fix crash when hovering over multiple level descriptions in the Open dialog
- Fix crash when Robot Manager tries to control a robot that has been absorbed
- Fix Active Display outputting NaN when there is only one symbol
- Fix configuring the default oil amount in factory dialog
- Fix incorrect counting of factory resources
- Fix graphics jittering on certain OpenGL ES devices
- Fix obscure hangs on older Android devices
- Fix game crashing on older OpenGL versions (~2.1)
- Experimental ARM64 builds for Linux and Windows
- Fix level loader being broken on big endian

## 2026.10.22
**[News article](https://principia-web.se/news/36)** - **[Release](https://github.com/Bithack/principia/releases/tag/2026.10.22)**

- Android: Update bundled CA store to remove roots related to the eMudhra certificate compromise
- Fix buffer overflow vulnerability in the featured level parser (Credit: Grace / Noxii)
- Further hardening of the featured level parser
- Fix touch input on Linux when using X11

## 2026.09.19
**[News article](https://principia-web.se/news/35)** - **[Release](https://github.com/Bithack/principia/releases/tag/2026.09.19)**

- A couple of dialogs on Android have been replaced with their Imgui implementations. (Guard Point, Key Listener, Animal, Sandbox mode, Event Listener, New level)
- New Windows build pipeline (smaller binaries, 32-bit builds...)
- Add swipe-to-scroll gesture for touch input in Imgui dialogs
- Fix synthesizer audio being garbled on some platforms
- Fix robot manager reporting incorrect arm angles with touchscreen controls
- Fix Imgui prompt dialog not pausing the level
- Fix Outdoor background not rotating when a Cam Rotator is used
- Fix main menu logo showing up as a black box on old GLES devices
- Allow running multiple instances of Principia with `--ignore-pipe`
- Bundle CA store for HTTPS certificate verification on Android

## 2026.08.16
**[News article](https://principia-web.se/news/33)** - **[Release](https://github.com/Bithack/principia/releases/tag/2026.08.16)**

- Replace all GTK dialogs with new Dear Imgui-based dialogs on desktop
  - GTK3 is now no longer a dependency of Principia
  - Fixes various issues where the game window loses focus or otherwise plays poorly with GTK dialogs which appear as their own window
  - The game now runs on Wayland again where available
  - Window no longer flickers in fullscreen mode on Windows
- New Sticky Note font, allow more lines of text on a single sticky note
- Improvements to the main menu
- Fix Checkpoint behaving weirdly outside of Adventure mode
- Improvements to the postprocessing pipeline
- Make bloom and gamma correction work on OpenGL ES (still not enabled on Android)
- Fix Android version crashing when no WebView provider is available
- Fix building and running on Haiku OS
- Fix building with SDL 3.2.X
- Initial Nintendo Switch homebrew port

## 2026.07.15
**[News article](https://principia-web.se/news/31)** - **[Release](https://github.com/Bithack/principia/releases/tag/2026.07.15)**

- Fix new Imgui-based play menu popup not showing up
- Revert to using X11 (using XWayland if on Wayland), fixes crashes on GNOME
- Use Imgui for the "New level" dialog on desktop
- Adjust font size in Imgui dialogs (should be more in line with the medium font size in the rest of the UI)
- Fix plastic polygon being editable while playing a level
- Fix crash in Imgui code when hiding the GUI
- Make sandbox menu appear when ESC key is pressed rather than released
- Remove redundant tooltip for timer objects

## 2026.07.09
**[News article](https://principia-web.se/news/30)** - **[Release](https://github.com/Bithack/principia/releases/tag/2026.07.09)**

- Update the game to use SDL3!
  - Mostly a technical change, though some things may work slightly better than before.
  - When building from source, you can use `USE_VENDORED_SDL3` to download and build SDL3, if you're e.g. on a Linux distro that doesn't have it in their package manager yet.
- Improvements for playing the game with a touchscreen on non-Android platforms (e.g. mobile Linux)
- Adjust the UI scale automatically based on the display density (previously only on Android)
- Allow switching the game to use OpenGL ES based on `use_gles` setting (most useful on Linux platforms without OpenGL available)
- Use Dear Imgui for the following dialogs on desktop:
  - Sandbox (hamburger) menu popup
  - Sandbox mode selection menu
  - Quickadd menu
  - Game (hamburger) menu popup
- Improve the package level selection menu
- Fix some more issues that occur when the window is resized (but it's still not perfect)
- Remove Luasocket library
- Windows: New redesigned installer!
- Windows: Replace `play_community_level.bat` in portable release with new `register-protocol-handler.exe` program
- Android: Fix level solutions for built-in puzzle package

## 2026.06.19
**[News article](https://principia-web.se/news/29)** - **[Release](https://github.com/Bithack/principia/releases/tag/2026.06.19)**

- Fix community site connectivity issues on some platforms

## 2026.06.06
**[News article](https://principia-web.se/news/28)** - **[Release](https://github.com/Bithack/principia/releases/tag/2026.06.06)**

- New directory structure for user data
- Location of user data has been moved on some platforms:
  - Windows: Now in `%APPDATA%\Principia` instead of `C:\Users\<User>\Principia`
  - Linux: Now in `~/.local/share/principia` (or $XDG_DATA_HOME) instead of `~/.principia`
- Fix the [[Gearbox]] object to no longer crash (see [this level](https://principia-web.se/level/1523))
- Set `SDL_HINT_APP_NAME` (used for e.g. Pipewire)
- Fix username being shown in the topleft even if you are not actually logged in
- Fix suction cup model being flipped
- Fix scaling of large ore blocks
- Improve the appearance of world borders
- Switch to latest appimagetool for Linux AppImage builds
- **Android**:
  - Enable LuaSocket library on Android
  - Fix navigation bar obscuring the game on Android 15
  - Fix crash when pressing F11 key on Android
  - Make links outside of the community site be opened in external browser
- **Desktop**:
  - Add button to LuaScript dialog to open external script folder for convenience
  - Fix game running slowly after logging in on desktop
  - Fix game changing size during load on Windows with a HiDPI display
  - Make Windows installer HiDPI aware
- **Technical**:
  - Switch from GLEW to GLAD (Principia no longer depends on GLEW)
  - Web version is now pretty usable (but still experimental)

## 2025.04.05
**[News article](https://principia-web.se/news/19)** - **[Release](https://github.com/Bithack/principia/releases/tag/2025.04.05)**

- Reintroduce puzzles as a level type that can be created in the sandbox!
- The Level Manager object now works again!
- Rework the play menu in the main menu
- Optimise initial model loading on Android
- Move some unimportant files that the game saves into a new cache location
- Increase maximum Max value of Condenser to 32
- Increase maximum Weight multiplier to 2.5
- Increase chunk render limit (means less likelihood of seeing chunk gaps)
- Hopefully make GTK dialogs less likely to appear under the main window
- Make window no longer resizable by default (can be enabled again in settings)
- **Bugfixes**:
  - Fix RC widget screen breaking on resize
  - Fix various other GUI elements not adjusting to window resize
  - Fix crash when reloading graphics with rubber objects in a level
  - Fix crash when deleting a selected cable object
  - Fix crash when destroying a dead robot's bomb
  - Fix textured pixel not copying properties when using copying command
  - Fix not being able to open older levels in the sandbox
  - Fix Sqrt gate outputting NaN from out-of-bounds values
  - Fix Linear decay output value not being clamped
  - Fix a lot of other signaling objects lacking proper clamping
  - Fix plastic density being incorrectly applied on Android
- **Technical**:
  - Switch to Clang for Windows and Linux builds (fixes some graphical glitches, otherwise should be unnoticeable)
  - Merge data folders into one
  - Distinguish builds by Git commit rather than build time
  - Source tree cleanups, some things have moved or been renamed when building from source
  - Improvements for the experimental web port
  - Update dependency library versions

## 2024.07.12
**[News article](https://principia-web.se/news/16)** - **[Release](https://github.com/Bithack/principia/releases/tag/2024.07.12)**

- Fix VSync being disabled on Android (oh no)
- Fix not being able to play levels from the browser on Android
- Fix GLEW crashing the game when running the game with SDL2's Wayland video driver
- Fix orphaned prompts crashing the game when trying to close them
- Fix building Principia on Alpine-based Linux distributions

## 2024.06.28
**[News article](https://principia-web.se/news/15)** - **[Release](https://github.com/Bithack/principia/releases/tag/2024.06.28)**

- Merge sound data directories across platforms (makes sounds stereo on Android and fixes some missing sound files)
- Fix crash when attempting to save the state of a level with a LuaScript in it
- Revert to old colour picker on desktop (makes it easier to select Pixel alpha)
- Allow changing the community site domain at runtime
- Fix issue when playing from different community hosts during same gameplay session
- Fix some (not all) issues when window is resized
- Fix building with GCC 14
- Various code cleanups
- **Lua:**
  - Add `entity:set_fixed_rotation`
  - Add `entity:is_fixed_rotation`
  - Add `entity:apply_force`
- **Desktop:**
  - Allow storing user data portably on all desktop platforms (not just Windows)
  - Show an error message when a segfault crash happens
  - Allow toggling fullscreen with F11
- **Windows:**
  - Fix installer installing duplicate data-shared folder
  - Fix segfault on very old unsupported OpenGL versions (it gives a more friendly error instead)
- **Linux:**
  - Don't use Debian's broken SDL2 library for AppImage
  - Allow enabling OpenGL ES at compiletime (`USE_GLES`)
- **Android:**
  - Update SDL2 to latest 2.30.3
  - Switch to CMake
  - Fix crash when opening puzzle levels
  - Drop support for Android KitKat (5.0 Lollipop is now minimum)
- **macOS:**
  - Experimental port to macOS now available

## 2024.02.29
**[News article](https://principia-web.se/news/13)** - **[Release](https://github.com/Bithack/principia/releases/tag/2024.02.29)**

- Give the Full health command pad a unique texture
- Revamp networking protocol
- Higher quality sandbox menu icons
- Misc. code cleanups and unused code removal
- **Android:**
  - Now available on F-Droid!
  - Fix x86_64 builds crashing
  - An x86_64 native library is now also provided
- **Linux:**
  - AppImage builds
  - Fix touchscreen input to work like on Windows (hopefully?)
  - Fix Quickadd dialog messing up on some DEs
- **Haiku:**
  - Initial port merged and is available to compile in the source tree

## 2023.12.26 (1.5.2 Beta 2023-12-26)
**[News article](https://principia-web.se/news/12)**

- Sticky Note limit has been raised to 32
- Limit of fluid particles has been increased
- Less risk of the game crashing when changing strength of connections
- Switch to CMake for the build system
- **Lua:**
  - `string` and `table` classes are enabled by default, alongside listening on input
  - `bit32` is now available
  - Fix `error(nil)` crashing the game
  - Block unsafe Lua functions
  - Add `entity:is_hidden`
  - Add `world:set_gravity`
  - Add `entity:set_angle`
- **Desktop:**
  - Upgrade to GTK3
- **Windows:**
  - Builds are now linked against UCRT
  - Add portable build (saves user data next to executable, a helper script for running community levels is provided)

## 2023.03.10 (1.5.2 Beta 2023-03-10)
**[News article](https://principia-web.se/news/9)**

- Add ability to toggle GUI with F2
- Use in-game ui::message instead of system toasts on Android (fixes failing game:message)
- Fix various bugs and freezes on Windows (Ball pipeline not working, Level chunk freeze...)
- Add ability to toggle object lock on N
- Removed object and item help texts, it will now open the Wiki instead

## 2022.12.31 (1.5.2 Beta 2022-12-31)
**[News article](https://principia-web.se/news/8)**

- First open source release!
  - Removed DEMO mode, LITE mode and license verification, now completely free and open source.
- New default community site! (principia-web)
  - Communicates with the community site over HTTPS now
  - The game can now play levels from any domain (e.g. the official community site archive)
- Linux support!
- Previously unused objects now available in the sandbox menu ([[Angular Damper]], [[Gear]], [[Magnet]], [[Electromagnet]] and [[Separator]])
  - These objects are partially unfinished and may have bugs or cause crashes. Be careful with them.
- Separator colour can now be configured through config menu
- Items no longer need to be unlocked through the adventure mode
- Object and item help text updates
- 64-bit builds available
- **Desktop:**
  - Window can now be resized
- **Windows:**
  - Installer improvements
- **Android:**
  - Dialog UI update (Holo -> Material)
  - Removed Facebook analytics (yuck)
  - App data now stored in scoped app storage (new API/Google Play requirement)
  - Fixed SFX Emitter dialog
