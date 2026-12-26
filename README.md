# Perion Loop

**The wrist band for the Perion post-phone system.**

Founder document. McNealy Technologies. Concept and early prototypes, building in public.

> The phone asked for both hands and both eyes. The next computer should ask for neither.

## What Perion Loop Is

Perion Loop is the wrist band in the Perion system: the physical anchor on the body, the quiet input surface, and the identity key for Perion OS.

Sight is for seeing. Voice is for asking. Loop is for acting without speaking aloud, and for knowing, continuously and calmly, that the system is yours and that you are present.

A phone is a rectangle you carry and consult. A band is something you wear and forget. That difference is the architecture. Loop has no screen competing for attention. It speaks in touch, listens for a small set of deliberate gestures, and holds the trust relationship between the wearer and the system. When Loop is on your wrist, Perion knows it is with its owner. When Loop comes off, Perion locks. Simple, physical, legible.

This is concept and early prototype work. There is no finished hardware here, and this document does not pretend otherwise. It is the founding specification: what Loop must do, what it must refuse to do, and how it fits the system around it.

## Why the Wrist

The wrist is already where people check the time, feel a pulse, and make small, private movements in public. It is reachable by the other hand, visible without raising a device, and socially understood. A tap on the wrist reads as nothing to anyone else in the room. That privacy is a feature.

Voice is powerful and voice is public. There are rooms where speaking to a computer is wrong: a meeting, a train, a quiet house at night, a conversation that matters more than the notification. Loop exists for those rooms. It gives Perion a silent channel in both directions: gestures in, haptics out.

## Gesture Vocabulary

The vocabulary is deliberately small. A gesture system that needs a manual has already failed. Four families of input cover the core of the system, and each one must earn its place.

### Tap

A single tap on the band confirms. Accept the suggestion, answer the prompt, mark the moment. A double tap steps back: dismiss, decline, undo the last small thing. Tap is the yes and no of the system, and it must work without looking.

### Swipe

A swipe along the band moves through options. Swipe forward for the next item, swipe back for the previous one. A list read aloud by Voice, or shown at a glance by Sight, becomes something you can browse with a thumb while your eyes stay on the world. Swipe is navigation, never confirmation, so browsing can never accidentally commit you to anything.

### Squeeze

A squeeze is the deliberate act. Pressing the band with intent opens a capture, starts or stops a recording the wearer has chosen to make, or arms a sensitive action that then needs a tap to confirm. Squeeze is hard to do by accident and easy to do on purpose, which is exactly the profile an explicit action needs.

### Wrist Turns

A turn of the wrist is context, not command. Turning the wrist toward you signals attention: I am listening, show me, tell me. Turning it away signals the opposite: not now, let it pass. The system may use wrist orientation to decide whether to surface something or hold it, but a wrist turn alone never sends, buys, deletes, or records anything.

### Conflicts and Accidental Input

Bands get bumped. Sleeves brush them, desks knock them, workouts shake them. The design rules follow from that reality:

- **Confirmations are cheap to reverse.** Anything a tap can do, a double tap can undo within a short window.
- **Destructive or sensitive actions need two different gestures.** Squeeze to arm, tap to confirm. One accidental motion cannot complete the sequence.
- **Motion context gates input.** When the motion sensors read running, lifting, or driving patterns, the gesture threshold rises and non-urgent prompts wait.
- **Ambiguity means silence.** If the system cannot tell a gesture from an accident, it does nothing and, if it matters, asks once through haptics. Doing nothing is always an acceptable outcome. Doing the wrong thing is not.

## Haptics Language

Loop speaks in touch. The language is small, consistent, and learnable in a day, because every pattern maps to one meaning everywhere in the system.

- **Notification:** one soft tap. Something arrived. It can wait, and the pattern says so.
- **Confirmation:** one short, firm tap. Done. Your action landed.
- **Alert:** two sharp taps, repeated once if unacknowledged. This one matters now: a person you chose to prioritize, a time you set, a boundary you asked the system to guard.
- **Navigation:** a light tick for each step as you swipe through options, with a slightly longer tick at the end of the list. You can feel where you are without looking.
- **Silent and ambient signals:** a slow, gentle pulse for ambient state, such as a breathing pace, a timer completing, or a direction cue at a turn. Ambient signals inform without interrupting, and they stop the moment you act on them.

No pattern shouts. Intensity is capped, patterns are distinct by rhythm rather than force, and the wearer can turn any category down or off. A band that buzzes like a phone has learned nothing from the phone.

## Sensors, Concept Stage

The following are concept-stage directions, not finished specifications:

- **Heart and health sensing:** heart rate and related signals for presence, exertion context, and the wearer's own health view. Health data belongs to the wearer, is shown to the wearer first, and is never a silent input to advertising or scoring.
- **Motion and IMU:** accelerometers and gyroscopes that make gestures readable, motion context measurable, and accidental input filterable.
- **Skin contact:** the band knows when it is worn and when it is not. This is the foundation of the identity model below.
- **Presence and proximity:** Loop can know, in concept, when Sight, a paired phone, a door, a car, or a trusted place is near, so Perion can adjust what it surfaces and what it keeps locked. Proximity is processed for the wearer's benefit, on the wearer's terms, with clear controls. It is not a location trail for anyone else.

Every sensor must justify its power draw, its privacy cost, and its place on the wrist. If a sensor does not make the system calmer, safer, or more capable for the wearer, it does not ship in the concept.

## Loop as Identity Key

Passwords were built for keyboards. A post-phone system needs identity that is physical, continuous, and effortless.

- **Presence means unlocked.** Loop on your wrist, in skin contact, paired to you, keeps Perion OS available to you without repeated sign-in rituals.
- **Removal means locked.** Take Loop off and the system locks. Hand Sight to someone else and it is a pair of glasses, not your life.
- **Pairing is explicit.** A new band, a new pair of glasses, or a new device joins the system through a deliberate pairing act the owner performs and can review and revoke. Nothing pairs silently.
- **Recovery is designed, not improvised.** Losing a band must be an inconvenience, not a catastrophe. The concept includes owner-controlled revocation and re-pairing, so a lost Loop becomes inert plastic and the system stays yours.

The privacy posture is plain: Loop proves presence to your own system. It does not broadcast your identity to the world, and it makes no silent tracking claims on you or anyone near you.

## Working With Sight, Voice, and Perion OS

Perion is one system with several surfaces:

- **Perion OS** is the operating system after the smartphone. It decides what matters, what can wait, and which surface should carry each moment.
- **Perion Sight** is the glasses: glanceable information, and the system's eyes and ears in the world when the wearer chooses to use them.
- **Perion Voice** is the spoken interface: short requests, short answers, in the moment.
- **Perion Loop** is the quiet interface and the key: gestures in, haptics out, presence established.

With Sight, the loop is complete. Sight shows the option, Loop confirms it with a tap. Voice asks the question, Loop answers yes or no in a meeting without a word spoken.

Without Sight, Loop still works. Haptics and voice alone carry the core: notifications you can feel and triage by gesture, answers you can hear, confirmations you can give silently, identity that stays established. Sight adds a visual layer. It is never a requirement for the system to be useful, because a system that only works in full kit is a system that fails on an ordinary day.

## Battery and Materials Thinking

Concept stage, stated as intent:

- **All-day intent.** Loop should be worn, not managed. The target is a full waking day of normal use with margin, and a charge routine that fits sleep rather than interrupting the day.
- **Charging approach.** A simple dock or magnetic charger by the bed, with a fast top-up for the days that run long. No proprietary ritual, no hunting for a cable in the dark.
- **Materials.** Durable, comfortable, and honest: materials that survive sweat, water, and daily wear, feel neutral against skin for sixteen hours, and age with dignity rather than peeling into embarrassment.
- **Replaceable strap thinking.** The strap is the part that touches fashion, fit, and wear. Making it replaceable extends the life of the electronics, lets the wearer change the look without changing the device, and keeps a worn strap from becoming a discarded computer.

Battery honesty is part of the brand. If a prototype lasts hours instead of a day, the document will say hours. Targets are labeled as targets.

## Privacy

Privacy in Perion is a design rule, not a settings page.

- **Explicit capture and control.** Recording, sensing, and sharing happen because the wearer chose them, through gestures like squeeze that cannot happen by accident.
- **The user owns the data.** Health signals, presence, gestures, and memory belong to the wearer. The system's job is to serve the wearer with that data, not to extract it.
- **Capture indicator philosophy.** Loop shares Sight's philosophy: when the system is capturing, that state is visible and felt, never hidden. A capture the wearer cannot tell is happening is a design failure, and a capture bystanders cannot tell is happening is a trust failure.
- **No silent tracking.** Presence and proximity exist to unlock, lock, and contextualize for the wearer. They are not a product sold to anyone else.

## The Forward View: 10, 15, and 20 Years

Loop is designed against a long horizon, the same forward view that runs through the Perion system:

- **10 years, phone-assisted wearables:** Sight and Loop pair with the phone, which supplies heavy compute while the wearables supply the interface. Loop proves the silent channel and the identity model.
- **15 years, the wearable becomes primary:** the phone fades to a pocket compute brick, battery, radio, and processor, carried and not looked at. Loop and Sight are the computer you actually use.
- **20 years, ambient intelligence:** intelligence is woven into glasses, wrist, ear, and environment, with the wearable as your personal, private anchor in that field. Loop's job endures: presence, permission, and a quiet way to act.

Interfaces will change across those horizons. The need for a trusted, physical, on-body anchor will not. That is the bet this repository documents.

## Concept-Stage Target Pricing

The following is concept-stage target pricing. These are targets for a concept in development, not prices for a finished product available to buy:

- **Perion Loop:** $249
- **Perion Sight:** $749
- **Bundle:** $899
- **Perion Mind:** $19/mo or $190/yr

## Status

Concept document. Building in public.

Perion is concept and early prototypes. This repository holds the founding document for Perion Loop and will grow as prototypes take shape: gesture tests, haptic pattern studies, identity model notes, and honest reports on what works and what does not.

Perion Loop is part of the Perion system:

- **Perion OS:** the operating system after the smartphone.
- **Perion Sight:** the glasses.
- **Perion Loop:** the wrist band, this repository.
- **Perion Mind:** the companion intelligence layer.
- **Perion Recall:** the signature spatial-memory app.

## Principles

- **Respect attention.** The band asks for the least of you: a tap, a glance at nothing, a feeling you already understand.
- **Build in public.** The thinking is here, in the open, where it can be challenged and improved.
- **Ship real things.** A concept earns its place by becoming a working prototype.
- **Own the layer.** Identity, input, and presence are platform decisions. Perion makes them deliberately.

The interface is about to disappear. Loop is how you hold on to it, quietly, on your wrist.

Sherod McNealy, Founder, McNealy Technologies, Charlotte, NC.
