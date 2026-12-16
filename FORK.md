# About this fork

Fork of [ashwanthbalakrishnan5/hermes-whatsapp-voice](https://github.com/ashwanthbalakrishnan5/hermes-whatsapp-voice)
v0.2.2. It adds calls with people other than the owner, with no access to the owner's agent:

- **Relay**: `POST /calls` with `callee`, `opening`, optional `label` and `max_seconds`. The call
  goes to that number, opens with `opening` word for word, and the voice has only `end_call`: no
  persona, no Hermes, no tools. Its own length limit (default 120 s, 15–600 s).
- **Reception**: when `HWV_OUTSIDE_DIR/calls.json` says `"answer": true`, a caller listed in
  `callers` gets a message-taking voice under the same limits, at most `per_hour` calls an hour.
  Every other caller is left ringing and reported as a missed call.
- Calls with others never reach Hermes (no summary run, no persona refresh). Each outcome is
  written to `HWV_OUTSIDE_DIR/calls-in/<id>.json` for the owner's own tooling to report. Without
  `HWV_OUTSIDE_DIR`, the owner gets a plain WhatsApp text instead.
- The setup sent to the voice service carries `hwv.mode` and `hwv.firstMessage`. Gemini Live does
  not know that field, so these modes need a bridge that reads it.

Owner calls behave as upstream.
