 Live refresh of the sequencer displays# Live refresh of the sequencer displays

`Sequencer >> display` and `Performance >> display` open windows that keep themselves up to date. When you change the performance or a sequencer from a Playground, the window redraws within about 200 ms. You never need to call `rebuild`.

## How it works

**The display polls. Coypu knows nothing about it.** There are no announcers and no hooks in Coypu, and Coypu has no reference to CoypuIDE. Each open window runs a Bloc repeated task (`BlRepeatedTaskAction`) every 200 ms. The task compares what the window shows with the current data and redraws only what changed.

- **`ICPerformanceDisplay`** checks which sequencers the performance holds, by identity (`==`, because `Sequencer` redefines `=`):
  - a new key adds a lane
  - a removed key drops its lane
  - a key that now holds a new sequencer (for example after `16 rumba to: #kick`) gets a new lane

  The lanes of unchanged sequencers are kept as they are. Then it asks each lane to check its own sequencer.
- **`ICSequencerDisplay`** keeps a copy of the `gates` and `notes` it last drew (`shownGates`, `shownNotes`) and compares them with the sequencer's current ones. So it also catches changes made in place, such as `seq gates at: 3 put: 1`.
- **While you type a note into a lane, that lane doesn't refresh**, so your typing is never wiped out.

## Why it doesn't hurt playback

- **The task runs in Bloc's UI thread** (user priority, 40). Coypu plays at `Processor timingPriority` (about 78–80), so the player always interrupts the UI and a display check can never delay a note.
- **A check is tiny:** per lane, two comparisons of arrays of 16–64 numbers, 5 times per second.
- **Redrawing happens only when something changed.**
- **The task belongs to the window.** It runs only while the window is open and stops when the window closes. With no window open, nothing runs.
- **Announcers would be worse for timing:** they run in the process that makes the change, which can be the high-priority player. Polling keeps all display work in the UI thread.

The cost is a delay of up to 200 ms before a change appears.

## Tuning

Change the delay in `refreshDelay`, defined in both `ICSequencerDisplay` and `ICPerformanceDisplay`:

```smalltalk
refreshDelay
	^ 200 milliSeconds