The bot can send notifications to your phone on successful and unsuccessful commands (e.g. `sendTeamsMining`, `reinforceDefense`, `reinforceAttack`, etc).

Follow these instructions for setup:

1. Open Telegram.
1. Enter `@Botfather` in the search tab and choose this bot.
2. Choose or type the `/start` command and send it.
3. Choose or type the `/newbot` command and send it. And follow Botfather's instructions.
4. Take a note of your token value e.g. `11112222:AAASBBBSDASD`. This is your `TELEGRAM_API_KEY`. And keep this private!
5. Enter `@your-newly-created-bot-name` in the search tab and choose this bot.
6. Choose or type the `/start` command and send it.
7. Enter `@username_to_id_bot` in the search tab and choose this bot.
8. Choose or type the `/start` command and send it.
9. Take a note of your ID e.g. `P.S. Your ID: 1122334455`. This is your `TELEGRAM_CHAT_ID`.

Then, set your .env file:

1. set `NOTIFICATION_IM=1` and `TELEGRAM_ENABLE=1`
2. set `TELEGRAM_API_KEY` and `TELEGRAM_CHAT_ID`
3. run `python3 -m src.tests.testSendIM`

If everything worked fine, you should receive a Telegram message on your newly created bot.

## Notify multiple users at once

To send Telegram notifications to more than one user, using same bot:

1. Create a group chat with the other person.
1. Add the bot to that chat group.
1. Configure the bot with the chat ID of the chat group.

## Credits

- Thanks to @yigitest for the first implentation of the TG notifications 💪
- Thanks to @nikohd12 for the chat group trick
