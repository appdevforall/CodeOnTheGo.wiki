# Keyboard shortcuts

Code on the Go supports keyboard shortcuts when you use a hardware keyboard. The built-in shortcuts follow legacy IDEs' default Windows/Linux keymap, so most of them may already be familiar. You can also add, change, or remove shortcuts by editing a keymap file.

Shortcuts make it easy to:

- **Move around the IDE.** Open the file tree, the build output, or file search without reaching for the screen.
- **Close things quickly.** Press Esc to close popups, the find bar, the file tree search, the drawer, and the bottom panel.
- **Match your habits.** Bind a key you already use in another IDE to an action in Code on the Go.
- **Remove shortcuts you don't want.** Free a key so it behaves the way it does without a shortcut.

Your customized keymap file always takes precedence over the built-in shortcuts. Code on the Go checks the file when you save it, when you return to the app after editing it elsewhere, and when you start the app. If it finds an error, it displays a message that describes the first problem. If the error is in one entry, Code on the Go skips that entry and applies the rest of the file. If the error affects the whole file, Code on the Go rejects the file and keeps the built-in shortcuts.

## Default shortcuts

| **Shortcut** | **What it does** | **Where it works** |
| --- | --- | --- |
| Ctrl+S | Saves all open files. | Editor |
| Ctrl+F4 | Closes the current file. | Editor |
| Ctrl+F | Opens the find bar to search in the current file. | Editor |
| Ctrl+Shift+F | Searches the whole project. | Editor |
| Ctrl+Shift+R | Replaces text in the whole project. | Editor |
| Alt+F12 | Opens the terminal. | Editor and project list |
| Ctrl+Alt+S | Opens Preferences. | Editor and project list |
| Alt+1 | Opens the file tree. Press it again to close the drawer. | Editor, including while you type in a text field |
| Alt+4 | Opens the build output. Press it again to collapse the bottom panel. | Editor, including while you type in a text field |
| Ctrl+Shift+N | Opens the file tree and moves to its search box, so you can find a file by name. | Editor, including while you type in a text field |
| Esc | Closes the topmost open item. See Esc closes one item at a time. | Editor, including while you type in a text field |
| Ctrl+Shift+Comma | Opens the keymap file. | Editor, including while you type in a text field |
| Ctrl+N | Creates a project. | Project list |
| Ctrl+O | Opens a project. | Project list |
| Ctrl+Shift+O | Clones a repository. | Project list |

Four shortcuts have no legacy IDE equivalent: Ctrl+N, Ctrl+O, and Ctrl+Shift+O on the project list, and Ctrl+Shift+Comma in the editor.

### Changes from earlier versions

Three shortcuts changed to match legacy IDEs:

| **Action** | **Earlier shortcut** | **Now** |
| --- | --- | --- |
| Open the terminal | Ctrl+Alt+T | Alt+F12 |
| Open Preferences | Ctrl+Comma | Ctrl+Alt+S |
| Close the current file | Ctrl+W | Ctrl+F4 |

Ctrl+W no longer closes the current file. In the editor, it selects the word at the cursor.

## How shortcuts behave

### Esc closes one item at a time

Each press of Esc closes the topmost open item, in this order:

1. Editor popups: code completion, signature help, diagnostics, and the text actions menu.
2. The find-in-file options popup.
3. The find bar.
4. The file tree search. The drawer stays open.
5. The drawer.
6. The bottom panel.

When the drawer is open and covers the editor, Esc closes the file tree search and then the drawer before it closes anything in the editor. If none of these items is open, Code on the Go handles Esc the way it normally does.

### Only the left Alt key triggers shortcuts

Alt shortcuts work only with the left Alt key. On some keyboard layouts, the right Alt key (also called AltGr) types characters such as `{`, so Code on the Go ignores it for shortcuts and you can keep typing those characters.

### Holding a shortcut runs it once

If you hold down a shortcut, it runs once. Key repeats are ignored.

## Open the keymap file

With a hardware keyboard connected and a project open in the editor, follow these steps:

1. Press Ctrl+Shift+Comma. Code on the Go opens the keymap file in the editor. If the file doesn't exist, Code on the Go creates it with no shortcuts, so you never have to create it yourself. A new file contains `{"version": 1, "bindings": []}`.

To edit the file from the terminal instead, open `~/.cg/keybindings.json`.

You can edit the file inside or outside of Code on the Go. Code on the Go reloads the keymap file when you save it in the Code on the Go editor, and when you return to the app after editing it elsewhere, such as in the terminal. You don't need to restart CoGo for your changes to take effect.

## Add a shortcut

To bind a key to a command or action, add an entry to the `bindings` list in the keymap file. Each entry is a set of fields in curly braces, separated by commas. For example, to open the Diagnostics tab in the bottom panel when you press Alt+6, follow these steps:

1. Open the keymap file. See Open the keymap file.
2. Add this entry inside the square brackets of `bindings`:

```json
{ "key": "alt+6", "command": "ide.command.bottomPanel.show", "args": { "tab": "diagnostics" } }
```

   Separate it from any other entries with a comma. A complete file looks like this:

```json
{
  "version": 1,
  "bindings": [
    { "key": "alt+6", "command": "ide.command.bottomPanel.show", "args": { "tab": "diagnostics" } }
  ]
}
```
3. Save the file. The shortcut works immediately.

### Fields in the keymap file

The file has two top-level fields.

| **Option** | **What to do** |
| --- | --- |
| `version` | Enter `1`. If you enter any other value or leave this field out, Code on the Go rejects the whole file. |
| `bindings` | Enter the list of shortcut entries. To use only the built-in shortcuts, leave the list empty. |

Each entry in `bindings` can have these fields.

| **Option** | **Required?** | **What to do** |
| --- | --- | --- |
| `key` | Yes | Enter the modifier keys, if any, followed by the key to press, joined with `+`. For example, `ctrl+shift+e` means hold Ctrl and Shift and press E. To use a key with no modifiers, enter only the key name, such as `escape`. |
| `command` | Yes | Enter the ID of a command or an action. To remove a built-in shortcut, enter `-` followed by the ID. See Remove a default shortcut. |
| `args` | No | Enter the command's arguments in curly braces. For example, `{ "tab": "diagnostics" }` tells `ide.command.bottomPanel.show` which tab to show. The Commands you can bind table lists each command's arguments. Leave this field out for actions and for commands that need no arguments. |
| `when` | No | To limit where the shortcut works, enter one or more context names in square brackets, separated by commas. For example, `["editor"]` limits the shortcut to the editor, and `["editor", "main"]` limits the shortcut to the editor and the project list. To make the shortcut work everywhere, leave this field out. The Contexts table lists the context names. |
| `inTextInput` | No | To make the shortcut work while the cursor is in a text field, such as a dialog input or the file search box, enter `true`. To prevent the shortcut from working in text fields, so it never interrupts typing, enter `false` or leave this field out. |

### How to write a key

The `key` field holds the keys you press for the shortcut. To write it, follow these rules:

- **Modifiers.** Use `ctrl`, `shift`, `alt`, and `meta`, each followed by `+` before the next part. The shortcut runs only when you hold exactly the modifiers you list. For example, `ctrl+e` doesn't run if you also hold Shift, and `e` doesn't run if you hold Ctrl.
- **Key names.** Use the name of the key, such as `e`, `1`, `comma`, `f4`, `escape`, `enter`, `tab`, `space`, or `dpad_up`. For any other key, find its constant in Android's `KeyEvent` documentation and drop the `KEYCODE_` prefix. For example, `KEYCODE_DPAD_UP` becomes `dpad_up`.
- **Case.** Uppercase and lowercase are the same. `Ctrl+Shift+E` and `ctrl+shift+e` work the same way.
- **One key combination only.** Each entry takes one combination. Code on the Go doesn't support a sequence such as `ctrl+k ctrl+s`, and it skips an entry that has one.

### Contexts

Use contexts in the `when` field to say where a shortcut works.

| **Context** | **Where the shortcut works** |
| --- | --- |
| `global` | On every screen. This is the default. |
| `main` | On the project list. |
| `editor` | In the editor. |
| `modal` | While a dialog is open. When a dialog is open, only `global` and `modal` shortcuts work. |

If more than one shortcut uses the same key, Code on the Go runs the shortcut with the most specific context. From most specific to least specific, the contexts are:

1. `modal`
2. `editor`
3. `main`
4. `global`

For example, if one shortcut on Alt+6 uses `["global"]` and another uses `["editor"]`, pressing Alt+6 in the editor runs the `editor` shortcut, and pressing it on the project list runs the `global` shortcut.

A shortcut in your keymap file takes precedence over a built-in shortcut on the same key, regardless of context.

If the first matching shortcut can't run, Code on the Go tries the next matching shortcut. For example, a shortcut that opens the file tree can't run when the file tree is unavailable. If no other shortcut uses that key, or none of the others can run, Code on the Go handles the key as if no shortcut existed.

### Commands you can bind

The `command` field can contain the ID of either of the following:

- **A command.** A command is a task that Code on the Go provides for use in shortcuts, such as showing a particular tab in the bottom panel. Command IDs start with `ide.command.` and are listed in the table below. Some commands need arguments, such as the name of the tab to show. Enter arguments in the `args` field.
- **An action.** An action is something you can already do by tapping an item in a menu or toolbar, such as saving all files. Actions never take arguments, so leave `args` out. The Action IDs of the default shortcuts table lists the IDs of the actions that have default shortcuts.

| **Command** | **Argument** | **Required?** | **What to enter** | **What it does** |
| --- | --- | --- | --- | --- |
| `ide.command.sidebar.show` | `destination` | Yes | A sidebar action ID, such as `ide.editor.sidebar.fileTree`. | Opens the drawer and shows the destination you entered, such as the file tree. If the drawer is already open and showing that destination, closes the drawer. |
| `ide.command.bottomPanel.show` | `tab` | Yes | One of these: `buildOutput`, `appLogs`, `ideLogs`, `diagnostics`, `searchResults`, `debugger`, `git`, or `profiler`. | Expands the bottom panel and shows the tab you entered. If the bottom panel is already expanded and showing that tab, collapses the bottom panel. |
| `ide.command.fileTree.findFiles` | None | Not applicable |  | Opens the drawer on the file tree and moves to its search box. It never closes the drawer. |
| `ide.command.keymap.openFile` | None | Not applicable |  | Creates the keymap file if it is missing, and opens it in the editor. |
| `ide.command.dismiss` | None | Not applicable |  | Closes the topmost open item. See Esc closes one item at a time. |

### Action IDs of the default shortcuts

To remove or change a default shortcut that runs an action, you need the action's ID. This table lists those IDs. Default shortcuts that run commands (Alt+1, Alt+4, Ctrl+Shift+N, Esc, and Ctrl+Shift+Comma) are not included in this table. The IDs of those commands are in Commands you can bind.

| **Shortcut** | **ID** |
| --- | --- |
| Ctrl+S | `ide.editor.files.saveAll` |
| Ctrl+F4 | `ide.editor.fileTab.close.current` |
| Ctrl+F | `ide.editor.find.inFile` |
| Ctrl+Shift+F | `ide.editor.find.inProject` |
| Ctrl+Shift+R | `ide.editor.replace.inProject` |
| Alt+F12 in the editor | `ide.editor.sidebar.terminal` |
| Ctrl+Alt+S in the editor | `ide.editor.sidebar.preferences` |
| Ctrl+N on the project list | `ide.main.createProject` |
| Ctrl+O on the project list | `ide.main.openProject` |
| Ctrl+Shift+O on the project list | `ide.main.cloneRepository` |
| Alt+F12 on the project list | `ide.main.openTerminal` |
| Ctrl+Alt+S on the project list | `ide.main.preferences` |

## Change a default shortcut

To run an action with a different key, add a shortcut for the action on the new key, and remove the default shortcut on the old key. For example, to save with Ctrl+Shift+S instead of Ctrl+S, follow these steps:

1. Open the keymap file. See Open the keymap file.
2. Add these two entries to `bindings`:

```json
{ "key": "ctrl+shift+s", "command": "ide.editor.files.saveAll", "when": ["editor"] },
{ "key": "ctrl+s", "command": "-ide.editor.files.saveAll" }
```

   The first entry adds the new shortcut. The second entry removes the default one: the `-` at the start of the `command` tells Code on the Go to remove that shortcut from the key instead of adding it. Without the `-`, the entry would bind Ctrl+S to the action instead of removing it. For more about removing shortcuts, see Remove a default shortcut.
3. Save the file. The change works immediately.

To assign a different task to a key that already has a default shortcut, add your own shortcut for that key. When you press the key, your shortcut runs instead of the default shortcut. The default shortcut stays in the keymap and runs only if your shortcut can't run at that moment (for example, if the command isn't available on the current screen). To prevent the default shortcut from ever running, remove the default shortcut, as in the example above.

### If your keyboard has no function keys

The default shortcuts for opening the terminal (Alt+F12) and closing the current file (Ctrl+F4) need function keys. If your keyboard doesn't have them, add shortcuts for those actions on other keys. See Add a shortcut, and find the IDs in Action IDs of the default shortcuts. Ctrl+F4 is the only default shortcut that closes the current file, so without a replacement you can't close a file from the keyboard.

## Remove a default shortcut

To stop a key from running a built-in shortcut, follow these steps:

1. Open the keymap file. See Open the keymap file.
2. Add an entry with these fields:
    - `key`: Enter the key of the shortcut to remove.
    - `command`: Enter `-` followed by the ID of the command or action that the shortcut runs. The Action IDs of the default shortcuts and Commands you can bind tables list the IDs.

   For example, to remove Ctrl+F4, which closes the current file, add this entry:

```json
{ "key": "ctrl+f4", "command": "-ide.editor.fileTab.close.current" }
```

   To remove the shortcut only in some contexts, also add the `when` field. For example, `"when": ["editor"]` removes the shortcut only in the editor. If you leave `when` out, the shortcut is removed in every context.
3. Save the file. The change works immediately.

This removes only built-in shortcuts. Shortcuts that you added in the keymap file are not affected.

## Fix keymap file errors

When Code on the Go reloads the keymap file and finds a problem, it shows one message that begins with the file name and describes the first problem found. Code on the Go writes every problem to the IDE log.

What happens next depends on where the problem is:

- If the problem is in one entry, Code on the Go skips that entry and applies the rest of the file.
- If the problem affects the whole file, Code on the Go rejects the file, and the built-in shortcuts stay in effect.

To fix a problem, edit the keymap file and save it again. If the file has more than one problem, the message names only the first, so check the IDE log for the others.

These messages can appear when you save the keymap file, when you return to the app after editing the file elsewhere, and when you start the app.

| **Message text** | **What it means** | **Code on the Go will** |
| --- | --- | --- |
| Keymap file is not valid JSON, followed by details | The file isn't valid JSON, for example because a comma or bracket is missing. | Reject the whole file. |
| Keymap file must be a JSON object | The file doesn't start with a curly brace. | Reject the whole file. |
| Unsupported keymap version, expected 1 | The `version` field is missing or isn't `1`. | Reject the whole file. |
| "bindings" must be an array | The `bindings` field is missing or isn't a list. | Reject the whole file. |
| Cannot read keybindings.json, followed by details | Code on the Go can't read the file. The built-in shortcuts stay in effect. | Try to read the file again the next time the app resumes. |
| Entry must be an object | An item in `bindings` isn't a set of fields in curly braces. | Skip the entry. |
| Entry has no "key" or Entry has no "command" | An entry is missing a required field. | Skip the entry. |
| "key" must be a string or "command" must be a string | The value isn't text in quotation marks. | Skip the entry. |
| "key" is empty | The `key` field has no text. | Skip the entry. |
| Malformed key *x* | The key has an empty part, such as `ctrl++e` or a trailing `+`. | Skip the entry. |
| Unknown modifier *x* in *key* | A modifier isn't `ctrl`, `shift`, `alt`, or `meta`. | Skip the entry. |
| Unknown key name *x* | The key name doesn't match any Android `KEYCODE_` name. | Skip the entry. |
| Key sequences are not supported yet: *x* | The `key` has more than one keystroke. Use one keystroke. | Skip the entry. |
| "when" must be an array of context names | The `when` field isn't a list. | Skip the entry. |
| Unknown context *x*, expected one of global, main, editor, modal | A context name isn't one of the four contexts. | Skip the entry. |
| "when" must name at least one context | The `when` list is empty. | Skip the entry. |
| "args" must be an object | The `args` field isn't a set of fields in curly braces. | Skip the entry. |
| Argument *x* must be a string, number or boolean | An argument has a list or a set of fields as its value. | Skip the entry. |
| "inTextInput" must be true or false | The value isn't `true` or `false`. | Skip the entry. |
| Command "-" names nothing to remove | A `command` is a lone `-`. Add the ID of what to remove after it. | Skip the entry. |
| Unknown command *x* | An ID that starts with `ide.command.` doesn't match any built-in command. Check the spelling against the list of commands. | Skip the entry. |
| Invalid arguments for *x*, followed by the reason | A command is missing a required argument, has an argument it doesn't take, or has a value that isn't allowed, such as a tab name that doesn't exist. | Skip the entry. |

Some problems, such as a misspelled action ID, show no message when you save the file. Actions and plugin commands register after the file loads, so Code on the Go checks their IDs and arguments only when you press the key. If the ID matches nothing or an argument is invalid, Code on the Go skips the shortcut, writes a warning to the IDE log, and tries the next shortcut on that key. If no other shortcut uses that key, or none can run, Code on the Go handles the key as if no shortcut existed.
