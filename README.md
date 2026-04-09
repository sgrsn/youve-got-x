# You've Got X

Chrome extension that displays X (Twitter) as a shell in your email inbox.

## Load locally

1. Run `npm run build`
2. Open `chrome://extensions`
3. Enable Developer mode
4. Choose **Load unpacked**
5. Select the `dist/` folder

## Alternative dev load

1. Open `chrome://extensions`
2. Enable Developer mode
3. Choose **Load unpacked**
4. Select this project folder if you want Chrome to load source files directly

## Scope

- **Inbox** maps to the X Home timeline
- **Sent** maps to the signed-in account's canonical profile timeline
- **Search** stays supported inside the Gmail shell
- DOM parsing only
- Read-only parody UI
- Compose / Archive / Delete / Star and similar Gmail controls are inert in this phase

## Verification

- `npm test`
- `npm run lint`
- `npm run build`
