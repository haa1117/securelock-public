# Engineering Challenges

## 1. Knowing when the user has really left

**Problem:** the app goes to the background for its own system screens too: the file picker, the fingerprint prompt, the share sheet.

**Approach:** a lock guard ignores backgrounding that the app itself caused, treats very short pauses as screen transitions, and always locks when the screen turns off.

**Trade-off:** every system screen the app opens has to be declared to the guard.

**Outcome:** the vault locks when the user leaves and stays open while the app is doing its own work.

## 2. Never storing the secret

**Problem:** a lock app that keeps the PIN or pattern readable defeats its own purpose.

**Approach:** only a salted hash of the PIN, pattern and recovery answer is stored; entry is checked by hashing again.

**Trade-off:** a forgotten PIN cannot be shown back, so a recovery path is required.

**Outcome:** the secret itself is not on disk.

## 3. Native services where Flutter cannot reach

**Problem:** watching for a locked app and covering it has to work while the Flutter UI is not running.

**Approach:** a Kotlin service and boot receiver handle locking, connected to the Flutter screens through platform channels.

**Trade-off:** more platform-specific code to maintain alongside Dart.

**Outcome:** locking continues after the app is closed and after a restart.
