# Work plan

*Last updated: 2026-10-06.* This page lists what is being worked on now and
the order of what comes next. It is updated as items are finished or the
order changes; the [issue tracker](https://github.com/FriendsofECCE/ECCE/issues)
has the details of each item. There are no dates; the order is the order of
work, not a schedule.

**8.x** (`stable-8`, latest [v8.18.6](https://github.com/FriendsofECCE/ECCE/releases/tag/v8.18.6))
receives bug fixes only. Everything below is 9.x work on `main`.

## Now: 9.0.0-alpha.6

The next preview, being tested (teaching calculation set, application,
session, launch and queue suites, and checks by hand on Debian 13). It
replaces 9.0.0-alpha.5, which was tagged but not released, because the
session identifier followed within a day.

- **A session identifier in place of `$DISPLAY`** ([#233](https://github.com/FriendsofECCE/ECCE/issues/233)):
  two `ecce` on one display are independent sessions, an `ssh -X` reconnect
  keeps the session, and session liveness no longer needs `/proc`.
- **Register Machines as a tabbed editor** ([#234](https://github.com/FriendsofECCE/ECCE/issues/234)):
  Machine, Connection, Codes (program, environment such as `g16root`,
  command line), Job script and Queues (limits and defaults); each setting
  shows where it comes from; grey examples in empty fields; a help page
  behind the window's Help button; a "Machine settings..." button in the
  Launcher; an administrator can change a central server's site settings
  from a client over ssh.
- **CONFIG**: site and user settings merged per key in the applications, as
  in the job script; `key: -` clears a site value; saving keeps hand edits.
- **File dialog**: file-type filter, typed paths, layout.
- **Builder**: File > New, Open..., Add Structure from File..., Close; Save
  As a calculation into any local folder.
- **Images without ImageMagick** ([#231](https://github.com/FriendsofECCE/ECCE/issues/231));
  local shells follow the Terminal preference; distinct run-state colours.
- **Groundwork for native clients** ([#232](https://github.com/FriendsofECCE/ECCE/issues/232)):
  no X Toolkit in the job store, X11 only on Linux.

## Next, in order

| # | Item |
|---|---|
| 1 | **Jobs followed by the ECCE server** ([#208](https://github.com/FriendsofECCE/ECCE/issues/208)), first version: the server submits and follows jobs on machines it reaches directly (so students can close their laptops), or a client that waits for the next login instead of reporting a failure. The choice depends on the open question in the issue. |
| 2 | **Vibrational spectrum viewer** ([#214](https://github.com/FriendsofECCE/ECCE/issues/214)): wavenumber axis high to low, IR and Raman in separate panes, zoom along the wavenumber axis. |
| 3 | **Native macOS client** ([#133](https://github.com/FriendsofECCE/ECCE/issues/133)): a full ECCE session runs on GitHub's macOS runner (local data folder, Organizer, Builder with a molecule in 3D); next are interactive tests on a real Mac and packaging (.app/.dmg). |
| 4 | **Windows**: a CI build on GitHub's Windows runners, then a test machine. Once native macOS and Windows builds work, local data mode becomes the default. |

## Alongside, when there is room

- **User help** ([#219](https://github.com/FriendsofECCE/ECCE/issues/219)):
  the "Getting started" chapter, checked against the program.
- **Bond visibility** ([#227](https://github.com/FriendsofECCE/ECCE/issues/227)).
- **Removing the vendored SGI Open Inventor** now that Coin3D is the default
  ([#166](https://github.com/FriendsofECCE/ECCE/issues/166)).

## Under consideration

- Jobs followed by the ECCE server for any machine, including centres
  with two-factor authentication ([#208](https://github.com/FriendsofECCE/ECCE/issues/208), options B-E).
- A queue editor that discovers a cluster's queues, with a job-script
  preview and a dry run ([#212](https://github.com/FriendsofECCE/ECCE/issues/212)).
- A standalone MO diagram tool.
