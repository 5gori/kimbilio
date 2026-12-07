# Kimbilio Sauti — USSD / IVR Menu Script (MVP)

**Shortcode (placeholder):** `*XXX#`  
**Languages (phase 1):** Kiswahili → English  
**Principle:** Emergency first. Short. Clear. Duress-aware.

---

## Entry

```
Karibu Kimbilio.
Refuge is closer than you think.

1. Kiswahili
2. English
```

---

## English branch (mirror in Kiswahili)

### Main
```
Are you safe right now?
1. Yes
2. No
3. Report something (anonymous)
4. Rights & hotlines
0. Exit
```

### If 2 — Not safe
```
If you are in danger, call 999 or 112 now.

1. I will call emergency
2. Request welfare check (to my Circle)
3. Discreet Haven contact request
4. Duress help (looks normal)
0. Back
```

**Duress (4):** Play brief “service unavailable / try later” style message while silently triggering pre-configured Circle / partner alert if the user has enrolled. Never reveal the silent action on the phone screen.

### If 1 — Safe
```
Thank you.
1. Anonymous community report (Radar)
2. Hear my rights (60 sec)
3. Join / manage Circle info
0. Exit
```

### Rights blurb (keep under 60s)
```
You can seek medical care. You can report to police when ready.
GBV support: 1195.
Childline: 116.
Emergency: 999 or 112.
Kimbilio is not an emergency service.
```

### Anonymous report
```
Select type:
1. Harassment / unsafe place
2. Transit risk
3. Other

Optional: send a short SMS after the prompt.
Your number is not shown on public maps.
Reports may need community confirmation before appearing on Radar.
```

---

## Operational notes
- Toll-free / zero-rate first seconds if partner allows (Africa's Talking negotiations).
- Log only what is needed; default private.
- No public naming of persons.
- Partner escalation paths documented before pilot launch.
