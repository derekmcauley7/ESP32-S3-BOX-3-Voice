# Voice timer notifications on your phone (Home Assistant 2026.12+)

Set a timer by voice and get a live countdown on your phone, plus a "timer done" alert with **Stop** and **+1 min** buttons.

This builds on the **timer list** that Home Assistant 2026.12 added: timers set on ESPHome voice satellites now live in Home Assistant, so automations can see them.

---

## What you need

- Home Assistant **2026.12 or newer**
- The **Home Assistant Companion app** on your phone, signed in to your HA
- Voice satellites whose firmware supports timers (for example, ESPHome-based Echo Dot conversions)
- **iPhone only:** allow Live Activities for the Home Assistant app
  (iPhone Settings → Apps → Home Assistant → Live Activities, and the Live Activities setting in the Companion app)

---

## Step 1: Find your timer list entities

1. Go to **Settings → Devices & services → Entities**.
2. Search for `timers`.
3. You should see one `timer_list.…` entity per satellite, e.g. `timer_list.kitchen_echo_timers`. Its state is the number of running timers.

Write down the entity IDs. If you don't see any, update the satellites' firmware first: the satellite must support timers.

Also find your phone's notify action: **Developer tools → Actions**, search `notify.mobile_app_`. It looks like `notify.mobile_app_your_phone`.

---

## Step 2: The countdown and done alert

**Settings → Automations → Create automation → ⋮ → Edit in YAML**, paste this, then change the **two things marked CHANGE**.

```yaml
alias: Voice timers – phone
mode: queued
triggers:
  - trigger: timer_list.timer_created
    target: &timers
      entity_id:            # CHANGE: your timer list entities
        - timer_list.kitchen_echo_timers
        - timer_list.bedroom_echo_timers
    id: running
  - trigger: timer_list.timer_unpaused
    target: *timers
    id: running
  - trigger: timer_list.timer_time_changed
    target: *timers
    id: running
  - trigger: timer_list.timer_paused
    target: *timers
    id: paused
  - trigger: timer_list.timer_finished
    target: *timers
    id: finished
  - trigger: timer_list.timer_cancelled
    target: *timers
    id: cancelled
variables:
  phone: notify.mobile_app_your_phone   # CHANGE: your phone's notify action
  t: "{{ trigger.timer }}"
  tag: "timer-{{ trigger.timer.timer_id | lower }}"
  room: "{{ area_name(trigger.entity_id) or state_attr(trigger.entity_id, 'friendly_name') }}"
  label: "{{ trigger.timer.name or ((trigger.timer.created_duration / 60) | round(0) | int ~ ' min timer') }}"
  paused: "{{ trigger.id == 'paused' }}"
  left: "{% set s = (trigger.timer.paused_remaining or 0) | int %}{{ s // 60 }}:{{ '%02d' % (s % 60) }}"
actions:
  - choose:
      - conditions:
          - condition: trigger
            id: [running, paused]
        sequence:
          - alias: Countdown on the phone
            action: "{{ phone }}"
            data:
              title: "{{ label }}"
              message: "{{ room ~ (' · Paused, ' ~ left ~ ' left' if paused else '') }}"
              data:
                tag: "{{ tag }}"
                live_update: true
                chronometer: "{{ not paused }}"
                when: "{{ as_timestamp(t.finishes_at, 0) | int }}"
                notification_icon: mdi:timer-outline
    default:
      - alias: Remove the countdown
        action: "{{ phone }}"
        data:
          message: clear_notification
          data:
            tag: "{{ tag }}"
      - if:
          - condition: trigger
            id: finished
        then:
          - alias: Timer done alert
            action: "{{ phone }}"
            data:
              title: "⏰ {{ label }} done"
              message: "{{ room }}"
              data:
                push:
                  interruption-level: time-sensitive
                action_data:
                  entity_id: "{{ trigger.entity_id }}"
                  timer_id: "{{ t.timer_id }}"
                  name: "{{ t.name or '' }}"
                actions:
                  - action: TIMER_STOP
                    title: Stop
                  - action: TIMER_AGAIN
                    title: +1 min
```

**What it does**

- Timer started, paused, resumed or changed → one countdown notification that updates in place (same `tag`).
- Timer finished or cancelled → the countdown is removed.
- Timer finished → an alert with **Stop** and **+1 min** buttons.

---

## Step 3: Make the buttons work

Create a second automation and paste this. Nothing to change.

```yaml
alias: Voice timers – phone buttons
mode: queued
triggers:
  - trigger: event
    event_type: mobile_app_notification_action
    event_data:
      action: TIMER_STOP
    id: stop
  - trigger: event
    event_type: mobile_app_notification_action
    event_data:
      action: TIMER_AGAIN
    id: again
variables:
  d: "{{ trigger.event.data.action_data }}"
actions:
  - alias: Remove the finished timer from the list
    action: timer_list.remove_timer
    target:
      entity_id: "{{ d.entity_id }}"
    data:
      timer_id: "{{ d.timer_id }}"
    continue_on_error: true
  - if:
      - condition: trigger
        id: again
    then:
      - alias: Start a new 1-minute timer
        action: timer_list.create_timer
        target:
          entity_id: "{{ d.entity_id }}"
        data: "{{ {'duration': '00:01:00', 'name': d.name} if d.name else {'duration': '00:01:00'} }}"
```

**Optional: make Stop silence the ringing.** That depends on your satellite's firmware. If it exposes a stop button, switch or action in HA (look on the device page for something like "Stop timer" or "Timer ringing"), add it as the first action, e.g.:

```yaml
  - action: button.press
    target:
      entity_id: button.kitchen_echo_stop_timer   # whatever your device exposes
```

---

## Step 4 (optional): See and control timers on a dashboard

Add a **Tile** card for each timer list entity. Tapping it opens a dialog with a progress bar and **+1 minute**, **pause** and **cancel**.

```yaml
type: tile
entity: timer_list.kitchen_echo_timers
name: Kitchen timers
icon: mdi:timer-outline
visibility:
  - condition: numeric_state
    entity: timer_list.kitchen_echo_timers
    above: 0
```

The `visibility` part hides the tile when no timer is running.

---

## Test it

1. Say: **"Set a 3 minute timer for tea"**. A countdown should appear on your phone.
2. Say: **"Pause the timer"**. It should show "Paused, 2:xx left".
3. Say: **"Resume the timer"**, then let it finish.
4. When the alert arrives, **long-press it** (or pull it down) to see **Stop** and **+1 min**.

Didn't fire? Open the automation → **⋮ → Traces** to see what happened.

---

## Tips and gotchas

- **Naming timers:** put the name after the duration: "set a 3 minute timer **for tea**" or "set a timer for 3 minutes **called tea**". "Set a tea timer for 3 minutes" usually loses the name.
- **Say "cancel", not "stop":** "cancel the timer" works with HA's built-in assistant; "stop the timer" may not.
- **Custom or AI conversation agents** may start timers but not pause, cancel or name them. If voice control of timers doesn't work, test with HA's built-in agent in your Assist pipeline.
- **Buttons are hidden on iPhone** until you long-press or pull the notification down. That's iOS. They show straight away on an Apple Watch.
- **The countdown itself has no buttons.** Use the done alert, the dashboard tile or your voice.
- **Android:** the Companion app has its own countdown-notification options. The `chronometer` and `when` fields above are a good starting point, but check the Companion app docs for your version.
- **Several phones:** duplicate the notify actions for each phone, or wrap them in a `repeat` over a list of notify actions.
