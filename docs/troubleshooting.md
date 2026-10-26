# Troubleshooting

What to check when tabctl finds no browsers, an extension will not connect, or commands fail.

## "No browsers found on D-Bus"

The most common failure: the CLI reached the session bus, but no mediator
is registered on it. In order of likelihood:

1. **The extension isn't installed or is disabled.** The mediator is
   launched by the browser through the extension. No extension means no
   mediator. Install it from the store:
   - Firefox / Zen: <https://addons.mozilla.org/en-US/firefox/addon/tabctl1/>
   - Chrome / Chromium / Brave / Brave Origin / Helium: <https://chromewebstore.google.com/detail/tabctl/baomblllgemcgbignhpbipgiofmjdhpn>

   Note: loading the extension as a *temporary add-on* (about:debugging)
   only lasts until the browser restarts.
2. **The browser wasn't restarted** after `tabctl install` wrote the
   native messaging manifest.
3. **The mediator crashed.** Check its log (see below).

Diagnostics:
```bash
# Is a mediator registered on the bus?
busctl --user list | grep -i tabctl

# Is the mediator process alive?
pgrep -af tabctl-mediator

# What does the mediator log say?
tail ~/.local/state/tabctl/mediator-*.log*
```

A different error, `cannot connect to D-Bus session bus`, means the
session bus itself is unreachable. Check `DBUS_SESSION_BUS_ADDRESS`.

## Extension not connecting

1. Check extension is enabled in browser
2. Verify native messaging host:
   ```bash
   ls ~/.mozilla/native-messaging-hosts/tabctl_mediator.json
   ls ~/.config/*/NativeMessagingHosts/tabctl_mediator.json
   ```
3. Check mediator is running:
   ```bash
   ps aux | grep tabctl-mediator
   ```

## Commands not working

1. Check D-Bus registration:
   ```bash
   dbus-send --session --print-reply --dest=org.freedesktop.DBus \
     /org/freedesktop/DBus org.freedesktop.DBus.ListNames | grep TabCtl
   ```

2. Check logs (one file per browser):
   ```bash
   tail -f ~/.local/state/tabctl/mediator-firefox.log
   ```

   The log is capped at 8MB. Once it passes that, the previous generation
   is kept alongside it as `mediator-firefox.log.1`, so a startup crash
   loop that filled the log is still readable there.
