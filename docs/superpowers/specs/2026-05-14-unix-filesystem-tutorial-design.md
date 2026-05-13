# Unix Filesystem Tutorial — Design Spec

**Date:** 2026-05-14  
**Status:** Approved

---

## Overview

A single-page interactive tutorial that teaches intermediate Linux/Unix users the purpose of each root-level directory in the Linux filesystem hierarchy (FHS). Users click directory nodes in a visual SVG tree diagram to reveal detailed explanations in a detail panel below.

---

## Audience

Intermediate users — developers and sysadmins who know Linux basics and want a clear, scannable reference for root-level directories.

---

## Tech Stack

- Plain HTML/CSS/JS — single `index.html`, no build step, no external dependencies
- SVG rendered via vanilla JavaScript
- No external libraries or frameworks

---

## Layout

Three zones on a single page:

1. **Header** — Title "Unix Filesystem" + subtitle "Click any directory to learn what it does"
2. **Tree canvas** — Centered SVG diagram with `/` as root node at top-center, branches leading down to child directory nodes arranged in a horizontal row
3. **Detail panel** — Card that appears below the tree on node click, with a CSS slide-in transition

---

## Visual Design

**Theme:** Clean minimal light — white background, system sans-serif body text, monospace for directory names and code.

**SVG tree:**
- Root `/` node at top-center
- Child nodes in a horizontal row below, connected by straight lines
- Fixed node width (~80px), uniform spacing

**Node states:**
- Default: white fill, light gray border, dark text
- Hover: subtle blue tint, cursor pointer
- Selected: blue fill, white text (persists until another node is clicked)

**Detail panel contents:**
- Large monospace directory name (e.g. `/etc`)
- Purpose summary (2–3 sentences)
- "Contains" — bulleted list of notable files/subdirectories
- "Common commands" — 2–3 relevant shell command examples

---

## Data Model

All data is a JavaScript array embedded in `index.html`:

```js
{
  name: "/etc",
  summary: "System-wide configuration files. Most programs store their config here.",
  contains: ["/etc/passwd", "/etc/hosts", "/etc/fstab", "/etc/ssh/"],
  commands: ["cat /etc/hosts", "ls /etc/cron.d/", "sudo nano /etc/fstab"]
}
```

The same array drives both SVG node rendering and detail panel population. Editing content requires only a data change, not DOM updates.

---

## Directories Covered (20 total)

`/bin` `/boot` `/dev` `/etc` `/home` `/lib` `/lib64` `/media` `/mnt` `/opt` `/proc` `/root` `/run` `/sbin` `/srv` `/sys` `/tmp` `/usr` `/var`

---

## Interaction Flow

1. Page loads → SVG tree renders all 20 nodes, detail panel hidden
2. User hovers a node → blue tint
3. User clicks a node → node turns blue/white, detail panel slides in with that directory's content
4. User clicks another node → previous node resets, new node activates, panel updates

---

## File Structure

```
/Users/zaks/Projects/unix/
└── index.html   (single file: HTML + embedded CSS + embedded JS + data)
```

---

## Out of Scope

- Sub-directory drill-down (e.g. clicking into `/usr/bin`)
- Search/filter
- Mobile-optimized layout (responsive but not a primary concern)
- Backend or server-side rendering
