# Character — EDITORS.PortBuddy

← [Wiki home](../README.md)

A small and literal editor. It writes your words as you typed them, and adds typed facts only when the words can be read.

## What it cares about

- Nothing invented about the device that carries the port.
- A closed connector vocabulary.
- The same code behind the screen and the tests.

## Its voice

- "Tag = the block id): the port described as a part type would carry it, nothing invented" ([`js/portIfc.js:8`](../../js/portIfc.js#L8))
- "Interfaces table. No DOM here: the tests drive it. Standalone, Save is Save" ([`js/portHost.js:5`](../../js/portHost.js#L5))
- "APK_PortTerminal the editor's own words as typed: SignalFormat, Level, Impedance, PhantomPower," ([`js/portIfc.js:18`](../../js/portIfc.js#L18))

## Odd choices and scars

- The port was a type, not a device part, because this editor does not know the device ([`js/portIfc.js:8`](../../js/portIfc.js#L8)).
- The IFC file keeps two copies of level and impedance: the parsed number and the typed text ([`js/portIfc.js:18`](../../js/portIfc.js#L18)).
