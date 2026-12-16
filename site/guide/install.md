---
outline: deep
---

<script setup>
import AaLink from "/src/AaLink.vue";
import InfoBox from "/src/InfoBox.vue";
</script>

# Installation

<InfoBox />

This page will guide you through the process of obtaining and installing PopClip
on your Mac.

## Obtaining PopClip

There are 2 ways to obtain PopClip:

- **Standalone (free trial, unlockable with license key)**: Download PopClip
  from the [downloads](/download) page on this website. The download is a zip
  file containing the PopClip app. Unzip the file and drag the PopClip app to
  your Applications folder.

<!-- - **Mac App Store**: PopClip is available to buy on the Mac App Store as a
  one-time purchase. <AaLink cfg="mas.storeUrl">View PopClip on Mac App
  Store</AaLink>. -->

- **Setapp**: <AaLink cfg="setapp.referralUrl">Setapp</AaLink> is a subscription
  service for Mac apps, offering access to hundreds of Mac apps for $14.99 per
  month. If you're a Setapp customer, PopClip is included in your subscription.
  Simply search for "PopClip" in the Setapp interface and click Install.

I refer to the above two variants of PopClip as _editions_. The editions share
the same features and abilities, and the only significant difference is the way
you obtain the app and how you buy it. There are some minor differences, which I
will point out where relevant.

### Requirements

The latest version of PopClip requires macOS 13.5 (Ventura) or later. It is
compatible with both Intel and Apple Silicon Macs.

<div class="info custom-block" style="padding-top: 8px">

Older versions of PopClip are available for older operating systems. See the
[downloads](/download) page.

</div>

### Free trial

When you first install the Standalone edition of PopClip, it operates in free
trial mode. The free trial mode includes all features, but after you have used
250 PopClip actions it will nag you to buy the app. You can
[buy a license key](/buy) to unlock the app and remove the nagging.

### Registering the license key

Your license key will be delivered to you as file whose name ends with
`.popcliplicense`. Save the license key file to your Mac and double click it.
PopClip will automatically open the file and register itself with the license
key.

::: tip Your license in iCloud

If you have iCloud enabled on your Mac, PopClip will automatically save your
license key to iCloud. If you have multiple Macs signed in to the same iCloud
account, the license key will be shared between them. It will also be waiting
for you when you install PopClip on a new Mac.

:::

## First launch

By now, you should have a copy of the PopClip app in the Applications folder (or
in the Setapp folder inside the Applications folder) on your Mac. Double-click
the PopClip app to launch it.

### Granting permission

When you first launch PopClip, its settings window appears and asks for
permission.

![PopClip requesting permission](./media/shot-ax-request-2026.11.png "PopClip asking for permission")

PopClip needs one macOS permission to read the text you select in other apps.
On macOS 27.3 and later it's called **System & App Protection Override**. On
earlier versions it's called **Device Control and Data Access** or
**Accessibility**. PopClip can't work without it.

PopClip only uses this permission to work with the text you select. All
processing happens on your Mac, and your selected text isn't stored or sent
anywhere unless you click an internet-connected action such as a web search. See
also the [Privacy Policy](/privacy).

On macOS 27.3, granting the permission takes a few more steps than it used to.
[Granting Permission](/guide/permission) walks you through them for every
version of macOS, and answers common questions about the warnings macOS shows.

After access is granted, the General settings pane will change to show its full
contents:

![Welcome to PopClip](./media/shot-general-welcome.jpg "General settings revealed")

Next, we will put PopClip though its paces!

## Uninstalling PopClip

Before we move on, let's take a moment to learn how to uninstall PopClip.

1. First, quit PopClip if it is running.

2. Drag the PopClip app from your Applications folder (or the Setapp folder
   inside the Applications folder) to the Trash.

3. Optionally, to also remove all PopClip settings, extensions, and supporting
   files from your Mac, delete the files and folders listed in
   [Paths and identifiers](/kb/paths).
