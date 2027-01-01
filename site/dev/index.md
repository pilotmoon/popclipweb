---
outline: deep
title: PopClip Extensions Developer Documentation
titleTemplate: false
prev:
  text: Privacy Policy
  link: /privacy
---

<!-- markdownlint-disable MD025 -->

# PopClip Extensions Developer Documentation :robot:

## Getting started

Here is a complete PopClip extension. To install it, select the whole block
of text, and PopClip will offer an "Install" action:

```js
// #popclip
// name: Hello
// icon: iconify:mingcute:wave-hand-line
const greeting = "Hello, " + popclip.input.text;
popclip.showText(greeting);
```

![](./media/anim-install-snippet-4.mp4 "Installing the extension by selecting its text.")

That is a [snippet](./snippets.md): plain text that PopClip installs straight
from a text selection. This one defines a
[JavaScript action](./js-actions.md) — everything after the comment header is
code, run when the action is clicked, in PopClip's
[JavaScript environment](./js-environment.md), with access to the selected
text and to PopClip itself through the global `popclip` object. (Wherever
these docs say JavaScript, that includes
[TypeScript](/dev/js-environment#typescript-support), which PopClip supports
natively.)

An extension defines one or more actions. The Hello extension above is the
simplest form: one action, whose code is the snippet body. From there, a
[module extension](./js-modules.md) can define everything in code — multiple
actions, options, and dynamic behavior, via `defineExtension()`.

## No-code actions

For common tasks, you don't need to write code at all. Four action types are
ready-made conveniences — declarative wrappers around things that can also be
done in JavaScript:

| Action Type                         | Description                                             | JavaScript equivalent      |
| ----------------------------------- | ------------------------------------------------------- | -------------------------- |
| [URL](./url-actions.md)             | Open a URL, with the selected text inserted as a query. | `popclip.openUrl()`        |
| [Key Press](./key-press-actions.md) | Press a key combination.                                | `popclip.pressKey()`       |
| [Service](./service-actions)        | Send the selected text to a macOS Service.              | `popclip.performService()` |
| [Shortcut](./shortcut-actions)      | Send the selected text to a macOS Shortcut.             | `popclip.runShortcut()`    |

## Classic script actions

Two further action types run a script that you provide to be run outside PopClip.
They predate the JavaScript environment, but they remain supported.

| Action Type                               | Description                | JavaScript equivalent      |
| ----------------------------------------- | -------------------------- | -------------------------- |
| [AppleScript](./applescript-actions.md)   | Run an AppleScript script. | `popclip.runAppleScript()` |
| [Shell Script](./shell-script-actions.md) | Run a shell script.        | `popclip.runShellScript()` |

## Snippets and Packages

A PopClip extension can be either a [snippet](./snippets.md) or a
[package](./packages.md). The following table summarizes the differences:

|                 | Snippet                                                                    | Package                                                                                            |
| --------------- | -------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- |
| What is it?     | Plain text: a script with a config comment header, or YAML config alone.   | A folder containing a config file plus other files such as icons, source files, and a readme file. |
| Install method  | PopClip can load it directly from a text selection.                        | Double-clicking it will open it in PopClip.                                                        |
| Distribution    | Can be copied and pasted as text, e.g. on forums, pastebins, etc.          | Can be downloaded as a file.                                                                       |
| Signing         | Not signed.                                                                | Can be signed.                                                                                     |
| Advantages      | Easy to create and informally share. No need for separate files.           | Easy for end user to install. Allows modular source code with complex functionality.               |
| Disadvantages   | Limited to what can be done with a single text file.                       | More complex to create. Steeper learning curve.                                                    |
| File extensions | None (direct selection); `.popcliptxt`, `.js`, `.ts`, `.yaml` (text files) | `.popclipext`&nbsp;(folder); `.popclipextz`&nbsp;(zipped folder)                                   |

### Package signing

Packages published in the [directory](/extensions/) are
digitally signed. Signing tells PopClip it can trust the extension. PopClip will install signed extensions without showing any
warning to the user.

If you create your own extension — whether snippet or package — it will be unsigned.

If an unsigned extension contains Shell Script actions or AppleScript actions, or has entitlements,
PopClip will display a warning dialog when you try to install it:

![Example unsigned warning.](../guide/media/shot-unsigned-warning.png#pref "Unsigned extension warning.")

If an unsigned extension is purely JavaScript (with no entitlements)
or contains only the [no-code action types](#no-code-actions), PopClip installs the extension without showing the warning.

Additionally, PopClip will not let you install an unsigned extension that replaces a signed extension with the same ID, nor will it let you install an unsigned extension whose identifier starts with `com.pilotmoon.`.

You can disable these signature checks by turning on [Developer Mode](#developer-mode).

## Developer Settings

PopClip has a Developer Settings window with options to help you while working on extensions.
To open it, go to the App tab in PopClip's settings, click the menu button in
the App Settings section, and choose **Developer Settings**. (Requires PopClip 2026.12 or later.)

![Developer Settings in the App tab menu.](./media/shot-developer-settings-menu.png#pref "Opening Developer Settings from the App tab.")

![Developer Settings window.](./media/shot-developer-settings.png#pref "The Developer Settings window.")

### Developer Mode

Turn on **Developer Mode** to install your own and modified extensions without
signature checks.

### Debug output

To help you when creating extensions, PopClip can send script outputs and other
debug info to the system log. To enable it, turn on **Extension debug output** in
[Developer Settings](#developer-settings). You can then view the debug output in
the Console app.

To also log the bodies of HTTP requests and responses, turn on **Include HTTP
bodies**. These can contain your text and account details, so take care when
sharing the output.

![Console app screenshot](./media/shot-console-window-2.png "Viewing PopClip debug output in the Console app.")

To filter the Console to show just PopClip extensions, enter Process "PopClip"
and Category "Extension" in the Search field.

You can add this as a saved search by clicking the Save button in the toolbar:

![Add Console app preset](./media/shot-console-preset-1.png "Adding a preset to the Console app.")

### JavaScript inspection

To inspect and debug your extension's JavaScript with Safari's Web Inspector, turn on
**JavaScript inspection** in [Developer Settings](#developer-settings), then Quit
and restart PopClip.

The inspector is in Safari's Develop menu. If you don't see that menu, turn on
"Show features for web developers" in Safari's Advanced settings.

## Show off your work

If you create an extension that others might find useful, you are welcome to
submit it for publication in the
[PopClip Extensions Directory](/extensions/). See
[Submit an Extension](/extensions/submit) for how it works.

## Getting help

If you have any questions or need help with developing an extension, post to
the [PopClip Forum](https://forum.popclip.app). I frequently check the forum
and will be happy to help you there.
