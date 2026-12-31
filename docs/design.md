# gradle-queue-bar: design

## Why

Somebody who runs several coding agents wants to see at a glance what builds, what waits and why.
[gradle-queue](https://github.com/xelon-ua/gradle-queue) tells it only to those who ask, in a terminal. This app
shows it in the menu bar.

## Goals

- The menu bar tells how many builds run, are paused and wait.
- One click shows the load of the last minutes against the limits of the queue, the budget and why it changed,
  the unfinished jobs with the reason they wait, and the last finished ones with how they ended.
- The output of a job, live. Cancelling a job.
- Nothing about the app matters to the queue: closing or killing it changes nothing for a build.
- It costs next to nothing, and less with a longer interval.

## Non-goals

- Linux. `gradleq status` shows the same in a terminal.
- Windows, in this repository: [gradle-queue-tray](https://github.com/xelon-ua/gradle-queue-tray)
  is the app for it, a project of its own that reads the same `gradleq watch`.
- Submitting builds, or changing the settings of the queue.
- A signed download. It is built from source.

## Approaches considered

1. **A menu bar app in a project of its own (chosen).** Always in view, nothing to keep open.
2. **A local web page** served by `gradleq`. Works on Linux too, but needs a port and protection from other
   pages in the browser and other users of the computer.
3. **A full-screen mode in the terminal.** No port and no build, but no real chart, and a poor place for long output.

How the app gets its data:

1. **One `gradleq watch` that keeps running (chosen).** A line of JSON per interval, 0.1 to 0.3% of a core with 20
   jobs. Its format is documented and has a version.
2. **`gradleq status --json` every time.** It starts Python each time, about 50 ms of CPU, and takes the lock of
   the queue.
3. **Reading the files of the queue.** Cheapest, but every change inside gradle-queue would break the app.

## How it works

```
gradleq watch --every 2 ──lines──▶ Watch ──Snapshot──▶ AppModel ──▶ menu bar, panel, output windows
gradleq cancel JOB      ◀───────────────────────────────┘
output.log of the job   ──LogTail──▶ output window
```

- **QueueCore** has no user interface: the format of `gradleq watch`, the process, the history of the load, the
  reading of a growing log, the wording. **BarUI** is the app, and
  **GradleQueueBar** only starts it.
- `AppModel` starts `gradleq watch` and starts it again 5 seconds after it ended, or when it has been silent for
  too long. What was seen last stays on screen, marked as such.
- `gradleq watch` ends by itself when the app is gone, however it went.
- The queue keeps less than a minute of readings, so the app remembers ten. The chart starts nearly empty after the app
  has started, and has a hole where the computer slept.
- The panel is built when it opens and thrown away when it closes, so the interval costs only the menu bar item.
- Of an output only the last megabyte is read at first, and at most four are kept in the window.
- An app started by macOS does not get `PATH` from the shell: `gradleq` is looked for in the usual places, or
  chosen by hand.
