---
title: "A Big Thank You to Our KDE Snap Testers: Core26 Progress and GLib Schema Fixes"
description: "Community testing helped uncover a GLib GSettings schema issue in KDE Core26 snaps, leading to a shared fix in the generate-snap-applications tooling."
pubDate: 2026-11-29
tags: ["kde", "snap", "core26", "snapcraft", "linux", "testing"]
---

The past few days have been busy in the world of KDE application snaps, and I want to take a moment to say something important:

**Thank you to everyone who has been testing, reporting issues, and helping move this project forward.**

Building an application is one thing. Getting it to work reliably across different desktop environments, distributions, and hardware is another. That is where community testing makes all the difference.

## Testing Makes the Difference

One of the most valuable parts of this work has been getting applications into the Snap Store's `edge` channel and having people test them outside my own development environment.

A snap that launches perfectly on my KDE Neon development machine may reveal an entirely different problem when tested on Xubuntu or another desktop environment.

That is exactly why I appreciate every report, every bit of feedback, and every person willing to install an experimental build.

These tests help uncover problems that might otherwise go unnoticed.

## Today's Fix: GLib and GSettings Schemas

One issue that surfaced during testing involved GLib's GSettings schemas.

Some applications had the schema XML files staged, but were missing the compiled schema cache they needed. This became apparent on Xubuntu, where the missing `org.gtk.Settings.FileChooser` schema exposed the problem. Gwenview also reported that no GSettings schemas were available.

The underlying issue was in the shared packaging workflow, rather than something that needed a one-off workaround in each application.

The fix is being handled in the `generate-snap-applications` tooling so that applications can benefit from it rather than requiring individual fixes.

The workflow now accounts for the required schema packages and the GLib utilities needed to compile the schemas during the Snapcraft priming stage. That produces the `gschemas.compiled` cache as part of the packaged application.

This is exactly the kind of improvement I want to see: a problem discovered through real-world testing, followed by a fix in the shared tooling that benefits future builds.

## A Growing Collection of KDE Applications

The project now has 20 application project directories in the workflow, covering a growing range of KDE applications.

Builds and testing are ongoing, and application availability in the Snap Store's `edge` channel will continue to expand as they are ready.

The goal isn't simply to produce a large collection of snaps. It is to make the process repeatable, improve the shared tooling, and deliver applications that work well for people using different Linux desktops.

## We Need More Testers!

If you enjoy trying out KDE applications, experimenting with Linux packaging, or simply want to help improve the availability of KDE software, I'd love to have you join us.

Install the applications available in the Snap Store's `edge` channel and put them through their paces.

Try them on different desktop environments. Open files, save files, test the features you normally use, and let us know what works and what doesn't.

When reporting an issue, please include:

- The application name.
- Your Linux distribution and desktop environment.
- What you were doing when the problem occurred.
- Any relevant terminal output or error messages.

Don't worry if you're not a developer. You don't need to understand Snapcraft or KDE Builder to be a valuable tester. Simply using the applications and reporting what you find is a tremendous help.

## Thank You!

To everyone who has already installed an edge build, tested an application, reported a problem, or offered encouragement: thank you.

This work is better because of your involvement.

There is still plenty to do, and I expect we'll uncover more issues along the way. That's part of the process. Every problem we find is another opportunity to improve the tooling and make the next build better.

**Let's keep testing, keep improving, and get more KDE applications into the hands of Linux users.**

And if you've been watching from the sidelines, now is a great time to jump in!
