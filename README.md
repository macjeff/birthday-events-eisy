# Birthday+Events for eisy

Never miss a birthday, anniversary or big event, and hear about the big ones ahead of time. Birthday+Events counts down to the next birthday, anniversary and event, flags milestones like 16, 21, 50 and a 25th anniversary, shows the traditional anniversary gift, and lists who is coming up in the next 30 days.

- Enter your own dates once: family, anniversaries, a box for yearly things like pet birthdays, gotcha days, memorials and a house anniversary, and a box for one-time events like a graduation or a trip.
- Pets get their own node: enter a dog or cat with its birth date and see its age in human years, worked out the way pets really age, not times 7.
- Each shows its date, days until, years, weekday and holiday, so a program can do something special on the day.
- Optional daily report at a time you choose, plus Next 7 Days and Events Today.
- Party mode examples in the instructions show how to light up the house, and how to have Alexa announce it with the Alexa Devices plugin.
- One program handles all your reminders: you choose how many days ahead, and the message names who it is.
- No account or internet needed.
- Supports direct UD Mobile alerts, no key needed, and Alexa alerts (requires the Alexa Devices plugin: https://github.com/macjeff/alexa-devices-eisy ).
- Both are off until you turn them on with phone_alerts = yes or alexa_alerts = yes on the Configuration page.
- Step by step instructions are in the plugin help.

7-day free trial.

Setup steps and details: https://github.com/macjeff/birthday-events-eisy

FULLY COMPATIBLE WITH NEW EISY PLUGINS.

## UD Mobile alerts, step by step
1. On your phone, install the UD Mobile app, sign in to your eisy and allow notifications.
2. Open the Birthday+Events Configuration page, add the setting phone_alerts with the value yes, and press Save.
3. Optional: to alert one UD Mobile group only, add alert_group with the group name exactly as UD Mobile shows it.
4. Reload the eisy page, open the Birthday+Events controller node and press Send Test Alert. Your phone gets a test alert.

## Alexa alerts, step by step (requires the Alexa Devices plugin)
1. In the eisy plugin store, install Alexa Devices (version 2.2 or newer): https://github.com/macjeff/alexa-devices-eisy
2. In your Amazon account, turn on 2-step verification with an authenticator app (text message codes do not work).
3. On the Alexa Devices Configuration page enter your Amazon email and password.
4. Type a new 6 digit code from the authenticator app in code within about 30 seconds, press Save and restart Alexa Devices once.
5. Wait about 2 minutes until your Echo devices show as nodes. Do not restart again while it says Signing in.
6. On the Birthday+Events Configuration page add the setting alexa_alerts with the value yes and press Save. No restart is needed.
7. Reload the eisy page, open the Birthday+Events controller node and press Send Test Alert. Your Echo says: Birthday+Events. Test alert. Spoken alerts are working.
Optional: alexa_device picks one Echo or speaker group by its name (for example Kitchen) or its number from the Alexa Devices Set Target list; empty means every Echo. alexa_message sets your own wording.

## Change log

1.0.0: First release.
