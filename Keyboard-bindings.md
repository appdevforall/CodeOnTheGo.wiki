Code On The Go supports keyboard shortcuts when you use a hardware keyboard. The
built-in defaults listed below follow legacy IDEs' default Windows/Linux keymap, so most
of them may already be familiar. An optional keymap file adds, changes and removes
shortcuts. Your keymap file always takes precedence over the built-in defaults.

## Where the file lives

`~/.cg/keybindings.json` in the terminal (the IDE's own data directory, under its home).

The easiest way to create and open it: press Ctrl+Shift+Comma in the editor (the command
`ide.command.keymap.openFile`, "Open keymap file"). It creates the file with no bindings
if it is missing, so you never have to create it yourself, and opens it in the editor. A
new file contains `{"version": 1, "bindings": []}`. This needs a hardware keyboard and a
project open in the editor.

The file is checked when you save it in CoGo's editor, when you return to the app (for
example after editing it from the terminal), and when the app starts, so changes apply
without restarting the IDE.

## Format

```json
{
  "version": 1,
  "bindings": [
    { "key": "alt+6", "command": "ide.command.bottomPanel.show",
      "args": { "tab": "diagnostics" }, "inTextInput": true },
    { "key": "ctrl+shift+l", "command": "ide.command.bottomPanel.show",
      "args": { "tab": "ideLogs" }, "when": ["editor"] },
    { "key": "ctrl+f4", "command": "-ide.editor.fileTab.close.current" }
  ]
}
```

Top level:

| Field | Required | Meaning |
|---|---|---|
| `version` | yes | Must be `1`. Any other value rejects the whole file. |
| `bindings` | yes | Array of binding entries. |

Each entry in `bindings`:

| Field | Required | Meaning |
|---|---|---|
| `key` | yes | One keystroke: modifiers and a key name joined with `+`, for example `ctrl+shift+e`. For a key with no modifiers, use only the key name, such as `escape`. |
| `command` | yes | A command ID or an action ID. A leading `-` removes a binding instead (see below). |
| `args` | no | Arguments for the command, as a JSON object. Only commands take arguments. |
| `when` | no | Array of context names where the binding applies. Default `["global"]`. |
| `inTextInput` | no | `true` lets the binding fire while a text field has focus. Default `false`. |

### Key names

- Modifiers: `ctrl`, `shift`, `alt`, `meta`. Case does not matter. `alt` is the left
  Alt key only. Keys pressed with the right Alt key (AltGr) never trigger a shortcut, so
  they type characters such as `{`.
- The key name is the part of an Android `KeyEvent.KEYCODE_*` constant after the prefix,
  in any case: `e`, `1`, `comma`, `f4`, `escape`, `enter`, `tab`, `space`, `dpad_up`.
- Modifiers must match exactly. `ctrl+e` does not fire when Shift is also held, and
  `e` alone does not fire when Ctrl is held.
- Only one keystroke per binding. A key with spaces, such as `ctrl+k ctrl+s`, is
  rejected for now; multi-key sequences are planned.

### Contexts (`when`)

| Name | Where the binding fires |
|---|---|
| `global` | Every screen. This is the default. |
| `main` | The main screen (project list). |
| `editor` | The editor screen. |
| `modal` | While a dialog is open. When a dialog is open only `global` and `modal` bindings can fire. |

When several bindings match one key, the most specific context wins (`modal`, then
`editor`, then `main`, then `global`). Your file always wins over the built-in defaults,
whatever the context. If the winning binding's command is disabled right now (for
example the file tree is not available), the next match is tried, and if none runs the
key passes through to the app as usual.

### Text fields

By default shortcuts do not fire while a text field (a dialog input, the file search box)
has focus, so typing is never stolen. Set `"inTextInput": true` to opt a binding in.
The defaults for the five `ide.command.*` shortcuts below opt in.

### Adding, changing and removing

- To add a binding, write an entry. To run an action on a different key, add a binding
  for the action on the new key and remove the default on the old key. For example, to
  save with Ctrl+Shift+S instead of Ctrl+S:
  `{ "key": "ctrl+shift+s", "command": "ide.editor.files.saveAll", "when": ["editor"] },`
  `{ "key": "ctrl+s", "command": "-ide.editor.files.saveAll" }`.
- To give a key that already has a default a different task, add a binding on that key;
  yours takes precedence. The default stays in the keymap and runs only if yours cannot
  run at that moment. To stop the default from ever running, remove it.
- To remove a default, give the same key and the target ID prefixed with `-`:
  `{ "key": "ctrl+f4", "command": "-ide.editor.fileTab.close.current" }`.
  Without `when` it is removed in every context; with `when` only in the listed
  contexts. A removal only affects the built-in defaults, not other entries in your
  own file.

## Commands you can bind

`command` accepts any command below, or the ID of any registered action (the entries in
menus and toolbars). An action ID takes no `args`. An `ide.command.*` ID that matches no
command is reported as `unknown command "<id>"` and its entry is skipped, since every
built-in command exists before the file loads. Any other ID that matches nothing at load
time is kept, since actions and plugin commands register later; it is checked when the
key is pressed.

| Command ID | Arguments | What it does |
|---|---|---|
| `ide.command.sidebar.show` | `destination` (required): a sidebar action ID, such as `ide.editor.sidebar.fileTree` | Opens the start drawer on that destination. Closes the drawer if it already shows that destination. |
| `ide.command.bottomPanel.show` | `tab` (required): `buildOutput`, `appLogs`, `ideLogs`, `diagnostics`, `searchResults`, `debugger`, `git` or `profiler` | Expands the bottom panel on that tab. Collapses it if it is already expanded on that tab. |
| `ide.command.fileTree.findFiles` | none | Opens the drawer on the file tree and focuses its search. Never closes. |
| `ide.command.keymap.openFile` | none | Creates the keymap file if missing and opens it in the editor. |
| `ide.command.dismiss` | none | Closes the innermost thing showing, one per press: editor popups (completion, signature help, diagnostics, text-actions menu), the find-in-file options popup, the find-in-file bar, the file tree search (leaving the drawer open with focus in it), the drawer, the bottom panel. While the drawer is open, the file tree search and the drawer come first, since the drawer covers the editor. Does nothing, and passes the key through, when none is showing. |

## Default shortcuts

| Key | Target | Context |
|---|---|---|
| Ctrl+S | `ide.editor.files.saveAll` | editor |
| Ctrl+F4 | `ide.editor.fileTab.close.current` | editor |
| Ctrl+F | `ide.editor.find.inFile` | editor |
| Ctrl+Shift+F | `ide.editor.find.inProject` | editor |
| Ctrl+Shift+R | `ide.editor.replace.inProject` | editor |
| Alt+F12 | `ide.editor.sidebar.terminal` | editor |
| Ctrl+Alt+S | `ide.editor.sidebar.preferences` | editor |
| Ctrl+N | `ide.main.createProject` | main |
| Ctrl+O | `ide.main.openProject` | main |
| Ctrl+Shift+O | `ide.main.cloneRepository` | main |
| Alt+F12 | `ide.main.openTerminal` | main |
| Ctrl+Alt+S | `ide.main.preferences` | main |
| Alt+1 | `ide.command.sidebar.show` with `destination` `ide.editor.sidebar.fileTree` | editor, works in text fields |
| Alt+4 | `ide.command.bottomPanel.show` with `tab` `buildOutput` | editor, works in text fields |
| Ctrl+Shift+N | `ide.command.fileTree.findFiles` | editor, works in text fields |
| Escape | `ide.command.dismiss` | editor, works in text fields |
| Ctrl+Shift+Comma | `ide.command.keymap.openFile` | editor, works in text fields |

Four shortcuts have no legacy IDE equivalent: Ctrl+N, Ctrl+O and Ctrl+Shift+O on the
project list, and Ctrl+Shift+Comma in the editor.

Holding a shortcut down fires it once; key repeats are ignored.

### Changes from earlier versions

Three shortcuts changed to match legacy IDEs:

| Action | Earlier shortcut | Now |
|---|---|---|
| Open the terminal | Ctrl+Alt+T | Alt+F12 |
| Open Preferences | Ctrl+Comma | Ctrl+Alt+S |
| Close the current file | Ctrl+W | Ctrl+F4 |

Ctrl+W no longer closes the current file. In the editor, it selects the word at the
cursor.

### Keyboards with no function keys

The defaults for opening the terminal (Alt+F12) and closing the current file (Ctrl+F4)
need function keys. Without them, add bindings for those actions on other keys, using the
IDs in the table above. Ctrl+F4 is the only default that closes the current file, so
without a replacement you cannot close a file from the keyboard.

## When something is wrong

A mistake in the file never removes the defaults and never crashes the IDE.

- A bad entry (unknown key name or context, unsupported multi-key sequence, unknown
  `ide.command.*` ID, missing or wrongly typed argument, argument on an action ID) is
  skipped. The rest of the file
  still applies.
- A file that is not valid JSON, is not an object, has no `bindings` array or has a
  `version` other than `1` is rejected whole. The defaults stay in effect.
- Each load shows one error message naming the file and the first problem. Every problem
  is written to the IDE log (`keybindings.json: ...`).
- If a binding refers to an ID that does not exist or an invalid argument is only found
  when the key is pressed, that binding is skipped with a warning in the log and the next
  binding on the key runs instead, such as the default. If none can run, the key does what
  it would without a shortcut.

If the file has more than one problem, the message names only the first; the IDE log has
all of them. The messages, each shown after `keybindings.json: `:

| Message | Meaning | Effect |
|---|---|---|
| `keymap file is not valid JSON: <details>` | The file is not valid JSON, for example a missing comma or bracket. | Whole file rejected. |
| `keymap file must be a JSON object` | The file does not start with a curly brace. | Whole file rejected. |
| `unsupported keymap version <value>, expected 1` | `version` is not `1`; `<value>` is `(missing)` when absent. | Whole file rejected. |
| `"bindings" must be an array` | `bindings` is missing or not a list. | Whole file rejected. |
| `cannot read keybindings.json: <details>` | The file could not be read. | Defaults stay in effect; read again on the next reload. |
| `entry must be an object` | An item in `bindings` is not an object. | Entry skipped. |
| `entry has no "key"`, `entry has no "command"` | A required field is missing. | Entry skipped. |
| `"key" must be a string`, `"command" must be a string` | The value is not text. | Entry skipped. |
| `"key" is empty` | `key` has no text. | Entry skipped. |
| `malformed key "<x>"` | The key has an empty part, such as `ctrl++e` or a trailing `+`. | Entry skipped. |
| `unknown modifier "<x>" in "<key>"` | A modifier is not `ctrl`, `shift`, `alt` or `meta`. | Entry skipped. |
| `unknown key name "<x>"` | The name matches no Android `KEYCODE_` constant. | Entry skipped. |
| `key sequences are not supported yet: "<x>"` | `key` has more than one keystroke. | Entry skipped. |
| `"when" must be an array of context names` | `when` is not a list. | Entry skipped. |
| `unknown context <x>, expected one of global, main, editor, modal` | A context name is not one of the four. | Entry skipped. |
| `"when" must name at least one context` | `when` is empty. | Entry skipped. |
| `"args" must be an object` | `args` is not an object. | Entry skipped. |
| `argument "<x>" must be a string, number or boolean` | An argument is a list or an object. | Entry skipped. |
| `"inTextInput" must be true or false` | The value is not `true` or `false`. | Entry skipped. |
| `command "-" names nothing to remove` | `command` is a lone `-`. | Entry skipped. |
| `unknown command "<id>"` | An `ide.command.*` ID matches no built-in command. | Entry skipped. |
| `invalid arguments for "<id>": <reason>` | A required argument is missing, an unsupported one is given, or a value is not allowed. | Entry skipped. |

A misspelled action ID or plugin command ID produces no message at load time. It is
checked when the key is pressed (see the previous bullet).
