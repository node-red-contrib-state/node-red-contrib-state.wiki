# Recipes

Short patterns for common tasks. See the [README](https://github.com/node-red-contrib-state/node-red-contrib-state#readme)
for the full reference.

## MQTT to shared state

**Purpose:** Turn an MQTT topic into a named state once, and let every flow depend on the state instead of
the topic. If the topic, broker or device changes later, only one place needs to change.

```
[mqtt in: home/livingroom/light] ──> [set-shared-state: isLivingRoomLightOn]

[get-shared-state: isLivingRoomLightOn] ──> [your logic ...]
[get-shared-state: isLivingRoomLightOn] ──> [dashboard / notification ...]
```

* The _set-shared-state_ node takes `msg.payload` as the new value and converts it to the state's data type.
* The _get-shared-state_ nodes send `msg.payload` (the value), `msg.topic` (the state name) and `msg.state`
  (value, previous value, timestamp, history, config). _Fire on_ decides whether they send on
  _State Change_, on _Initializing_ (current value at startup or deploy) or on _Both_.
* A state only changes if the new value differs from the current one, so repeated or retained MQTT
  messages with the same payload don't trigger the flows again.

**Watch out with Boolean states and text payloads:** with the Boolean type _true/false_, the strings
`"true"`, `"false"`, `"1"` and `"0"` are converted as expected, but any other non-empty string becomes
`true` – including `"OFF"`. If your device sends `ON`/`OFF` (or similar), set the state's Boolean type to
_String_ and enter `ON`/`OFF` as the true/false strings (matching ignores case; the state value is then the
string `ON` or `OFF`), or convert the payload with a _change_ or _function_ node before _set-shared-state_.

## How long has it been in this state?

**Purpose:** Find out how long a state has had its current value, e.g. "the window has been open for
more than 10 minutes".

The state's `timestamp` is the time of the last change in milliseconds (`Date.now()`). It is only updated
when the value actually changes, and it is restored after a redeploy and, with _Persist_ on, after a restart.

From a _get-shared-state_ node (function node after it):

```javascript
const since = msg.state.timestamp;
if (!since) {
    return null;            // never changed yet, duration unknown
}
msg.payload = {
    value: msg.state.value,
    durationMs: Date.now() - since,
    durationMin: Math.round((Date.now() - since) / 60000),
};
return msg;
```

From anywhere, e.g. a function node triggered by an _inject_ node every minute:

```javascript
const win = (global.get("state") || {}).isWindowOpen;
if (!win || !win.timestamp) {
    return null;
}
const openMinutes = (Date.now() - win.timestamp) / 60000;
if (win.value === true && openMinutes > 10) {
    msg.payload = `Window open for ${Math.round(openMinutes)} minutes`;
    return msg;
}
return null;
```

A get-shared-state node only sends on init and on change, so a "longer than X" check needs a periodic
trigger such as an inject node (or a _trigger_ / _delay_ node started by the change).

## Upgrading to 1.7: the Persist option

**Purpose:** Know what changes for existing state nodes when you update from 1.6 or earlier.

* **Existing nodes keep their behavior.** Up to 1.6 a state was saved to disk only if _History_ was greater
  than 0. State nodes without the new _Persist_ setting are therefore treated as _On_ if _History_ > 0 and
  _Off_ if _History_ is 0. The editor shows that value when you open the node; it is stored in the flow
  once you close the dialog with _Done_ and deploy.
* **New nodes default to _On_.**
* **_History_ no longer controls saving.** It only sets how many history entries are kept. Use _Persist_ to
  decide whether a state is saved. _Off_ writes nothing, but still loads an existing state file on startup.
* **_History interval_ (formerly "Saving interval") only rate-limits history.** Up to 1.6 it also limited how
  often the state was written to disk, so the file could lag behind the current value. Now every change is
  saved (with _Persist_ on); the interval only decides whether a new history entry is recorded. A missing,
  empty or invalid value means 0, i.e. every change is recorded (up to 1.6 a missing value could stop
  saving altogether, #13).
* **The backup file is opt-in.** Only _On, keep backup file_ writes a `<name>.bkp` next to the state file.
  If the state file is missing or broken on startup, it is restored from the backup and a broken file is
  kept as `<name>.corrupt`. Existing nodes never switch to this mode automatically.
* **Writes are atomic.** State files are written via `<name>.tmp` and renamed, so a crash doesn't leave a
  half-written file. Leftover `.tmp` files are removed on startup.
* 1.7 declares Node-RED 3.0 or later and Node.js 14 or later in package.json.
