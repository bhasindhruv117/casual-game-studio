# Verification

## Each build
- Logic tests pass, and the log has no compile errors or exceptions.
- An automatic play mode runs many levels, checks each result and exits with an error count.
- A screenshot mode captures each screen and the middle of each animation, at 16:9, 20:9 and one wider size. Look at the pictures: blank frames, clipped text, wrong colours and layer order rarely show up in tests.

## On an emulator or phone
- Compare the hash of the installed build with the file you will deliver.
- Send real touches: overlapping two-finger taps, fast bursts, double taps on buy and continue buttons, pinch, pan, long press.
- Force-stop straight after progress and purchases. Also try missing, cut-off and corrupt save files.
- Try Back on every screen, Home and resume, no network, and a cold start recorded frame by frame.
- Log which graphics API is active. Each API you ship needs its own run.

## Crashes
1. Save the raw log before restarting anything.
2. Do not blame the emulator or the game without a control. Run an empty app on the same setup, then add one suspect at a time.
3. Check the reported counts against the logs.
4. Changing a setting to avoid the crash is a mitigation. Keep the issue open until the cause is known or a phone clears it.

## Machine care
- Unity batch mode fails while the same project is open in the Editor. Never close the user's Editor.
- Omit `-quit` with `-runTests`, or the results are lost.
- Use a separate emulator image for tests. Stop only the processes you started.

## Only a phone can settle
Smoothness, touch feel, sound, haptics, real cold start time and ARM builds. List these as untested until a phone has run the build.
