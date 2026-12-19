# Privacy and secrets

A screen recording shows more than the speaker means to. Check every episode, every part, before conforming.

## Sweep (automatic)

Every display track at 4 fps, 168x105:
- **Chat-app green** areas (light bubbles ~#D9FDD3, dark-mode ~#005C4B / #144D37) covering > 3% of the frame.
- **App-switch flashes:** a big frame change that reverts within ~0.75 s (a window flashing past during Cmd-Tab).
Any hit: look at the full-resolution frames, then blur or cut. A one-second flash of a chat window once leaked
passwords and API secrets into a published video; it had to be blurred in the upload and the credentials rotated.

## Look for these by eye (contact sheets)

- Developer/store dashboards listing the user's other apps, account names, account IDs, revenue.
- Email lists (testers, users), contact forms with addresses, phone numbers.
- Terminal output with tokens, keystore paths and passwords, `.env` files, cloud consoles.
- Browser autofill dropdowns, notification banners.

## Fix

- **Pixelate** (24 px blocks on Y, U, V) in the pointer pass, by source time, so it survives every re-cut.
- A layout that comes and goes (a dashboard visited several times): find it automatically with template matching on a
  distinctive element (e.g. the account avatar), once a second, then blur each run with a 0.75 s lead and 1.75 s tail.
  Cover every layout variant (side panel open/closed, banner pushing content down).
- A stretch where nothing happens but private data shows (windows dragged around): cut it instead.
- Items the user shows on purpose (a business phone number, a public website) can stay: list them in the final
  message so the user can decide.
- Subtitles never spell out an email, phone number or account ID.
