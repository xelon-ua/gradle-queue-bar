# gradle-queue-bar

The queue of [gradle-queue](https://github.com/xelon-ua/gradle-queue) in the macOS menu bar. gradle-queue lets
the Gradle builds of several coding agents take turns on one computer; this app shows what builds, what waits
and why. On Windows the same is
[gradle-queue-tray](https://github.com/xelon-ua/gradle-queue-tray).

![The panel: load, budget and jobs](docs/panel.png)

- **Menu bar:** how many builds run, are paused and wait.
- **Load:** CPU and memory of the last 10 minutes against the limits at which builds start and are paused. Point
  at the chart for the numbers of a moment.
- **Budget:** how many builds may run side by side, and why that changed last.
- **Jobs:** directory, command, agent, time, and what a job waits for. The last 20 finished ones with their exit
  code, duration and pauses.
- **Output:** click a job. It follows the build live.
- **Cancel:** the ✕ of a job; it asks once more.

The app only watches. Quit it or kill it, and no build notices.

## Install

It needs macOS 14 or newer, Xcode 16 or newer, and gradle-queue with the `gradleq watch` command.

```bash
git clone https://github.com/xelon-ua/gradle-queue-bar.git
cd gradle-queue-bar
make install
```

This builds the app, puts it into `~/Applications` and starts it. To have it after every login, add it in System
Settings → General → Login Items.

**Update:** `git pull && make install`. **Remove:** `make uninstall`.

## Good to know

- **Refresh every** sets how often the app looks at the queue: 1 to 30 seconds, 2 at first. A longer interval
  costs less.
- The chart fills up while the app runs: the queue itself remembers less than a minute.
- `gradleq` is looked for in `~/.local/bin`, `/opt/homebrew/bin`, `/usr/local/bin` and
  `~/.local/share/gradle-queue/bin`. When it is somewhere else, the app asks for it.
- A queue in another place than `~/.gradle-queue` needs `GRADLEQ_HOME` in the environment of the app:
  `launchctl setenv GRADLEQ_HOME /path`, then start the app again.

How it works inside, and why: [docs/design.md](docs/design.md).

## Develop

```bash
make test          # all tests; they use a script in the place of gradleq
make e2e GRADLEQ=../gradle-queue/bin/gradleq
                   # the app against a real queue in a temporary directory
make screenshots   # every state of the app as a picture, in build/screenshots
make app           # build/Gradle Queue Bar.app
```

## License

[MIT](LICENSE)
