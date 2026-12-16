---
outline: deep
---

# Granting Permission

PopClip needs one macOS permission to work. It uses it to read the text you
select in other apps, and to copy and paste on your behalf when you click an
action. Without it PopClip can't do anything, so this is the first thing to set
up after installing.

The permission has had three different names over the years, and on macOS 27.3
Apple made it a lot more involved to grant. This page walks you through it step
by step, then answers the questions people most often ask.

| Your macOS version  | What the permission is called      | Instructions                        |
| ------------------- | ---------------------------------- | ----------------------------------- |
| macOS 27.3 or later | System & App Protection Override   | [Below](#macos-27-3-and-later)      |
| macOS 27.0 to 27.2  | Device Control and Data Access     | [Below](#macos-27-0-to-27-2)        |
| macOS 26 or earlier | Accessibility                      | [Below](#macos-26-and-earlier)      |

## macOS 27.3 and later {#macos-27-3-and-later}

On macOS 27.3, apps can no longer bring up a permission prompt themselves. You
add PopClip to the list in System Settings by hand. It takes about a minute.

### Step 1: Open System & App Protection Override

<!-- TODO: once the app update ships, describe PopClip's button opening this pane directly. -->

Open **System Settings** and go to **Privacy & Security → System & App
Protection Override**.

![](./media/shot-sapo-pane.png#h400 "System & App Protection Override, before PopClip is added")

### Step 2: Add PopClip to the list

Click the **+** button at the bottom left of the list and choose PopClip from
your Applications folder. If you got PopClip from Setapp, it's in the Setapp
folder inside Applications.

### Step 3: Choose Override System Protections

macOS asks what you want PopClip to be able to control. Click **Override System
Protections**, the grey button on the left. (The red button is Choose Apps,
which is different.)

![](./media/shot-sapo-choose-apps.png#h400 "Choose Override System Protections")

The other option, **Choose Apps**, limits PopClip to specific apps. See
[Can I limit PopClip to certain apps?](#limit-to-certain-apps)

### Step 4: Click all five OK buttons

macOS now shows a warning with five sections. Each one has its own **OK**
button, and you need to click all five before you can continue. The last one is
further down, so scroll down to reach it. I explain what these warnings mean for
PopClip [further down this page](#are-the-warnings-true).

![](./media/shot-sapo-warning.png#h600 "Click each of the five OK buttons")

### Step 5: Click Allow System & App Protection Override

Once all five are confirmed, each OK button changes to **Undo** and the button
at the bottom becomes clickable. Click **Allow System & App Protection
Override**, then enter your password when macOS asks for it.

![](./media/shot-sapo-warning-confirmed.png#h600 "Click Allow System & App Protection Override")

PopClip now appears in the list. You don't need to restart PopClip. Its settings
window will change to show its full contents, and PopClip is ready to use.

![](./media/shot-sapo-list.png#h400 "PopClip in the System & App Protection Override list")

## Older versions of macOS

### macOS 27.0 to 27.2 {#macos-27-0-to-27-2}

On these versions the permission is called **Device Control and Data Access**.
Click **Request Device Control and Data Access** in PopClip's settings window,
and macOS shows this dialog:

![](./media/shot-ax-dialog-goldengate.png "macOS Device Control and Data Access dialog")

Click **Open System Settings**, then turn on the switch next to PopClip. You'll
be asked for your password to confirm.

![](./media/shot-ax-settings-goldengate.png "Device Control and Data Access in Privacy & Security")

### macOS 26 and earlier {#macos-26-and-earlier}

On these versions the permission is called **Accessibility**. Click **Request
Accessibility Access** in PopClip's settings window, and macOS shows this
dialog:

![](./media/shot-ax-dialog-tahoe.jpg "macOS Accessibility dialog")

Click **Open System Settings**, then turn on the switch next to PopClip. You'll
be asked for your password to confirm.

![](./media/shot-ax-settings-tahoe.jpg "Accessibility in Privacy & Security")

## Questions and answers

### Why does PopClip need this permission? {#why-needed}

PopClip works inside other apps. To show its bar, it needs to know what text
you've selected, and to carry out actions like Copy and Paste it needs to press
⌘C and ⌘V for you. macOS only allows that for apps you've given this
permission. There isn't a narrower permission that would do the job.

### The warnings say PopClip can read all my data. Is that true? {#are-the-warnings-true}

The warnings describe what _any_ app with this permission could do. Apple shows
the same five warnings for every app, whatever it actually does. They're a
description of the permission, not of PopClip.

Here's what PopClip actually does with it:

- It notices when you select text, so it knows when to appear.
- It reads the text you've selected, in the app you're using.
- When you click an action, it sends the keystrokes that action needs, such as
  ⌘C to copy or ⌘V to paste.

Everything happens on your Mac. PopClip doesn't store or send your selected text
anywhere, except when you click an action that uses the internet, such as a web
search. See the [Privacy Policy](/privacy) for the details.

### Why isn't PopClip in the Accessibility list? {#not-in-accessibility}

On macOS 27.3, Apple kept the name **Accessibility** for a new, separate list
that's only for assistive tools like screen readers and voice control. You can't
add apps to it yourself. PopClip, along with most other utilities that work
across apps, now goes in **System & App Protection Override** instead. Follow
the [steps above](#macos-27-3-and-later).

### Can I limit PopClip to certain apps? {#limit-to-certain-apps}

Yes. In [Step 3](#step-3-choose-override-system-protections), click **Choose
Apps** instead and pick the apps you want PopClip to work in. PopClip will then
only work in those apps.

Each app you add has a pop-up menu next to it. For best results, set it to **At
Any Time** for each one.

<!-- TODO: screenshot of the Choose Apps list with At Any Time selected. -->

I recommend Override System Protections for most people, because PopClip is
designed to work wherever you select text. But if you only want PopClip in one
or two apps, Choose Apps is a perfectly good way to set it up.

### Why is PopClip showing in the menu bar indicator? {#menu-bar-indicator}

macOS 27.3 adds an indicator to the menu bar that shows which apps have recently
used System & App Protection Override. PopClip is in there because it uses the
permission every time you select text. It doesn't mean anything unusual is
happening.

<!-- TODO: verify on release build; screenshot of the indicator, collapsed and expanded. -->

You can turn off the Live Activities switch for PopClip in System & App
Protection Override, which stops it showing there. You'll need to enter an
administrator password. macOS keeps a small indicator in the menu bar however
you set this up.

### I clicked the button in PopClip and nothing happened {#nothing-happened}

On macOS 27.3, apps can no longer show the permission prompt, so the button in
PopClip's settings window does nothing at the moment. I'm working on an update to fix that. In the
meantime, open **System Settings → Privacy & Security → System & App Protection
Override** yourself and follow the [steps above](#macos-27-3-and-later).

### I upgraded macOS. Do I need to do anything? {#after-upgrade}

Usually not. If PopClip already had permission before you upgraded, it keeps it.
macOS moves it into System & App Protection Override for you.

If PopClip stops working properly after an upgrade, try
[removing and re-adding the permission](#remove-and-re-add).

### PopClip isn't working properly. What can I try? {#remove-and-re-add}

Removing PopClip from the permission list and adding it again fixes a lot of
problems, especially just after a macOS upgrade.

1. Quit PopClip.
2. Open **System Settings → Privacy & Security → System & App Protection
   Override** (or **Device Control and Data Access**, or **Accessibility**, on
   older macOS).
3. Select PopClip in the list and click the **–** (minus) button to remove it.
   Remove it fully. Don't just switch it off.
4. Add PopClip again by following the [steps above](#macos-27-3-and-later), or
   the steps for [older versions](#older-versions-of-macos).
5. Open PopClip.

### Why did Apple change this? {#why-the-change}

Apple says the change gives you clearer control over apps that can control other
apps. It comes as AI agents that can operate your Mac have become common. The old single
switch didn't distinguish between an assistive tool and an app that can operate
your whole Mac. The new setup makes that distinction, at the cost of a few more
clicks for utilities like PopClip.
