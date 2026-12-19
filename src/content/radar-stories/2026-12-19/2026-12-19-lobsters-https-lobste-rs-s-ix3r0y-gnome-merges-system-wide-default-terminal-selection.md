---
story_id: story_1af2cbf8404d48f9ba7c12c679bf103e
authors:
  - blogs.gnome.org via alemi
date: 2026-12-19
generated_at: 2026-12-19T13:09:54.901Z
source: lobsters
section: programming
tags:
  - terminal-intent
  - gnome-desktop
  - glib
  - default-terminal
  - desktop-integration
title: GNOME merges system-wide default terminal selection
url: https://blogs.gnome.org/ignapk/2026/12/07/flatpak-stf-finalizing-terminal-intent
why_read: Desktop and terminal developers can evaluate the standardized intent, merged GLib support, and remaining integration work.
status: in_progress
source_published_at: 2026-12-19T11:16:40.000Z
source_external_id: https://lobste.rs/s/ix3r0y
source_adapter: rss
discussion: https://lobste.rs/s/ix3r0y/now_you_can_change_gnome_default_terminal
discussions:
  - source: lobsters
    url: https://lobste.rs/s/ix3r0y/now_you_can_change_gnome_default_terminal
interest_score: 6
utility_score: 7
novelty_score: 7
depth_score: 7
impact_score: 6
---

The Terminal Intent specification has been accepted after GNOME and KDE reviews, and support has merged into GLib’s 2.91.0 development release. GNOME Settings now provides a system-wide default-terminal selector.

Ptyxis supports the intent, and GNOME Shell’s “Run a Command” dialog was adjusted to use it when terminal output is requested. GNOME Console has an implementation awaiting review, while GNOME Files support remains under review by Nautilus developers.

The work gives desktop and terminal developers a shared integration point for launching terminals and selecting defaults. Testing requires a custom GNOME OS image and, for switching terminals, nightly Ptyxis.
