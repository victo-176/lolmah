# lolmah

Telegram OTP delivery and panel-forwarding bot.

## Main commands

- `/start` - open the user menu
- `/raigo` - grant temporary admin access (owner key optional: `/raigo <key>`)
- `/cancel` - cancel the current step
- `/history` - view OTP history

## Key features

- DM OTP cards show the full phone number; OTP group posts mask the number (+23470****93939) and keep the OTP unmasked.
- The full SMS body is quoted in DM and group cards, even when a code is found.
- Long SMS bodies are split safely for Telegram's message limit.
- Shared group formatting uses premium emoji and safe copy buttons.
- The OTP group auto-delete timer is configurable in Admin Settings (`otp_group_autodelete`, 0 = keep forever).

Run the test suite with `PERSISTENT_DIR=/tmp/botdata python3 tests/test_otp_send_path.py` (or run each `tests/test_*.py`).
