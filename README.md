# nullvoice

Null Voice is a minimal Android app that stops Bluetooth headphones from launching Google Assistant or Gemini.

It registers a single invisible activity as a handler for VOICE_COMMAND and VOICE_SEARCH_HANDS_FREE. Once you select it as the Bluetooth voice-wake target in system settings, the headset's assistant trigger (HFP AT+BVRA) goes to Null Voice instead of Google. The activity calls finish() in onCreate(), so the trigger is swallowed and nothing appears on screen.

- No background service, no permissions, no launcher icon. It runs on demand, like a socket-activated handler.
- In-call headset controls (answer, end call) still work, because the headset handles them directly.
- Google Search, voice typing and the rest of the system are unaffected.
- To undo it, uninstall the app.