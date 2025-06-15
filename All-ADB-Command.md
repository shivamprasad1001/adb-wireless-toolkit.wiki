# Keyboard & Text Input

Action | Command
-- | --
Type text | `adb shell input text 'Your_Text_Here'`
Send Enter | `adb shell input keyevent 66`
Send Space | `adb shell input keyevent 62`
Backspace/Delete | `adb shell input keyevent 67`
Clear field (trick) | `adb shell input keyevent 123 && adb shell input keyevent --longpress 67`

### KeyEvent Codes:

Key | Code
-- | --
Home | 3
Back | 4
App Switch | 187
Power | 26
Volume Up | 24
Volume Down | 25
Mute | 164
Play/Pause | 85
Next | 87
Previous | 88
Wake up screen | 224
Sleep screen | 223


# 