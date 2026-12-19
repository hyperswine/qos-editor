# Editor

A QOS desktop app: a minimalist text editor for FP-RISC and qsh, with builds and live checks.

It is an ordinary QOS SDK project (see QOS `docs/2026-12-18-REAL-APPS.md`):
it builds with the installed SDK alone (0.9.2) and imports only the public
`qos/desktop`, `qos/ui`, `qos/scene`, `qos/editbuf`, `qos/program` and `qos/qsh` modules.

Permissions (`qos.toml`): `"/" = "read"`, `"/home"` and `"/tmp"` `= "write"`, `"/services/compiler" = "use"`. A job outside them is refused with a
message saying what to add.

```sh
qos build                                       # build/editor.qa
qos disk create data/test.disk                  # once
qos disk add data/test.disk build/editor.qa       # installs /apps/editor.qa
qos run data/test.disk
```

Keys: ^S save, ^shift-S save as, ^O open, ^N new, ^F find, ^G go to line, ^Z/^Y undo/redo, ^B build (a .qsh file: annotate), ^J output. Unsaved work is kept in `/home/.editor/session` and reopened.

Builds and live checks need the compiler daemon (`qos-fprd`) on `$FPRD_SOCK`; `qos run` does not start one yet, and without it the Editor says "no compiler server".

^R runs a program with a `main` as a confined process of its own (SDK 0.9.2): its output goes to the output panel and ^R again stops it. A program with an `app` (std/hosted: init, update, view, subs) runs in the panel (SDK 0.9.3): its frames drawn there and the keys its own; ^J gives them back to the text and to it again. It may use files under `/home/` only, and asks the Editor for each. Not here yet: live preferences or the control endpoints of the onboard Editor.
