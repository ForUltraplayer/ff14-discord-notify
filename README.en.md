# FF14 Discord Notify (KR)

[한국어](README.md)

Discord notification triggers for the FF14 Korean server, built on ACT + Triggernometry.

You can check your party status on Discord even while you are away from the keyboard during party recruitment.

## Features

| Feature | Description |
|------|------|
| Duty matched | Discord notification when you apply for a duty |
| Party member joined | Notification when someone joins the party (`Name@Server` format) |
| Party member left | Notification when someone leaves the party (`Name@Server` format) |
| Party disbanded | Notification when a same-server or cross-world party is disbanded |
| Ready check | Notification when a ready check starts and its result (○/×) |
| Recruitment complete | Notification when all slots are filled and Party Finder recruitment ends |
| Party chat relay | Relays party chat messages to Discord (`Name@Server: message` format) |

> Party members on the same server are shown as `Name`, and members from other servers as `Name@Server`.

## Requirements

- [Advanced Combat Tracker (ACT)](https://advancedcombattracker.com/)
- FFXIV ACT Plugin (for the Korean server)
- [Triggernometry](https://github.com/paissaheavyindustries/Triggernometry) 1.2.0.0 or later (party chat relay uses `func:replace`)
- Discord Webhook URL


## Installation

### 1. Create a Discord Webhook

Create a webhook in the Discord channel where you want to receive notifications.

Click the **gear icon** (Edit Channel) next to the channel.

![Channel settings](images/1.png)

In the **Integrations** tab, click **Webhooks**.

![Integrations > Webhooks](images/2.png)

Click **New Webhook** to create a webhook.

![New webhook](images/3.png)

Set the webhook name, click **Copy Webhook URL**, then click **Save Changes**.

![Copy URL and save](images/4.png)

### 2. Import into Triggernometry

Start ACT and click the **Plugins** tab.

![Plugins tab](images/6.png)

Click the **Triggernometry** tab.

![Triggernometry tab](images/7.png)

Click the **Import** button at the top.

![Click Import](images/8.png)

Select **Load from file or URI**, specify the path to `FF14_Discord_Notify_Portable.xml`, and click **Next**.

![Specify file path](images/9.png)

Check the trigger structure and click **Import**.

![Confirm import](images/10.png)

When the import finishes, a `FF14 Discord Notify (Portable)` folder appears in the trigger list.

![Import complete](images/11.png)

### 3. Set the Webhook URL

Type the following in the in-game chat box (paste the webhook URL you copied).

```
/e !notify_set https://discord.com/api/webhooks/YOUR_WEBHOOK_URL
```

![In-game setup](images/12.png)

If a `Webhook Linked!` message arrives in Discord, the setup succeeded.

![Discord notification result](images/13.png)

### Unset the Webhook

```
/e !notify_off
```

### Test

```
/e !ff14notify_test
```

If a `Webhook OK!` message arrives in Discord, everything is working.

## Tips

Create in-game macros for
/echo notify_set {webhook URL}

/echo notify_unset
to make these easier to use.

## Known Limitations

- **Korean server only** (based on the ACT Korean server plugin)
- Other party members' job names cannot be shown (memory reading limitation of the ACT Korean server plugin)
- Auto-translate/icon characters in front of names (in-game icon characters) are not shown when relayed to Discord
- If a party chat message contains `$`, `{`, or `}`, only the part before that character is relayed (prevents Triggernometry variable expansion)

## Troubleshooting

| Problem | Solution |
|------|------|
| Webhook does not connect | Check that the URL starts with `https://discord.com/api/webhooks/` |
| No response to `/e !ff14notify_test` | Check that the triggers were imported into Triggernometry and that the folder is Enabled |
| Party chat is not relayed | Check in the ACT log that the party chat channel code is `000E` |

## Notes

- Using ACT and its plugins is a gray area under the FF14 Terms of Service
- You are responsible for any consequences of using these triggers
- The Discord Webhook URL is private information; do not share it publicly

## License

MIT License
