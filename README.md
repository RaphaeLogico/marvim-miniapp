# marvim-miniapp

A [Telegram Mini App](https://core.telegram.org/bots/webapps) with a date and time picker for the reminders of [Marvim](https://github.com/RaphaeLogico/Marvim), a personal assistant bot. It replaces typing dates in chat with a native picker. The interface is in Portuguese.

<img src="docs/screenshot.png" width="400" alt="Date and time picker with an Agendar button">

## How it works

1. In the bot, the `/lembrete` flow shows a keyboard button that opens this page with the reminder id in the URL (`?id=1234`).
2. The page suggests a time one hour ahead, rounded up to the next five minutes.
3. The user picks a date and time and taps **Agendar**.
4. The page sends the choice back to the bot with `Telegram.WebApp.sendData`:

```json
{ "id": 1234, "quando": "2026-10-09T09:00" }
```

The bot validates the data again. The check in the page only saves a round trip.

## Design decisions

- **One time zone.** Times are always Lisbon time (`Europe/Lisbon`), whatever the device's time zone.
- **Button in the page.** The Telegram `MainButton` did not appear on Android when the app was opened from a keyboard button, so the page has its own.
- **Fails gracefully.** The submit button is wired up first. If a later step fails in an older WebView, the user can still schedule.
- **No build step.** A single `index.html` with plain JavaScript that follows the Telegram theme colours.

## Running it

Serve `index.html` over HTTPS and set its URL as the `web_app` of a keyboard button in your bot. Outside Telegram, the page shows a message and disables the button.

## License

[MIT](LICENSE)
