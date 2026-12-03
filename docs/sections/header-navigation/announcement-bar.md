---
title: "Announcement Bar"
sidebar_label: "Announcement Bar"
---

import SectionMeta from '@site/src/components/SectionMeta';
import DocVideo from '@site/src/components/DocVideo';

## Announcement Bar

<SectionMeta version="v1.0.0" />

The Announcement Bar is a slim banner displayed at the very top of every page, above the header. It is used to communicate key messages such as promotions, shipping offers, or store announcements. You can add several announcements and show them side by side, rotate them on mobile, or scroll them across the bar. From v2.6.0, each announcement can also show a [countdown timer](#countdown-timer).

![](/img/docs/e91c7a0728e6.jpg)

## Main Settings

### Behavior

- **Enable animation:** Enable this toggle to scroll the announcements continuously across the bar. When it is off, announcements are shown side by side on desktop and rotate every 5 seconds on mobile.
- **Animation speed:** Set the scrolling speed. Choose between Very Slow, Slow, Normal, and Fast.

### General

- **Enable users to close the bar:** Enable this toggle to display a close button that allows visitors to dismiss the announcement bar. Once closed, the bar stays hidden for that visitor for 24 hours.

### Colors

- **Text color:** Set the color of the text displayed in the announcement bar.
- **Background color:** Set the background color of the announcement bar.
- **Countdown timer color:** Set the color of the countdown timer. Leave it empty to use the text color.

### Large Screen Version

- **Text scale large screen:** Adjust the font size of the announcement bar text on large screens.

### Mobile Version

- **Text scale mobile screen:** Adjust the font size of the announcement bar text on mobile devices.

---

## Announcement Bar Block

Each Announcement Bar block represents a single message displayed in the bar.

- **Text:** Enter the message text to display in this announcement bar block. To place a countdown timer inside the text, type `[timer]` where it should appear.
- **Link:** Set an optional URL that the announcement links to when clicked.
- **Open link as a new window:** Enable this toggle to open the link in a new browser tab.

### Countdown Timer

<SectionMeta version="v2.6.0" />

Add an end date to an announcement to show a live countdown, for example for a sale that ends at midnight.

<DocVideo src="/img/docs/annoucement-bar-countdown.mp4" autoPlay playsInline muted loop style={{width: "100%", marginBottom: "20px", borderRadius: "8px"}} />

- **End date and time:** Enter when the countdown ends, in the format `YYYY-MM-DD HH:MM`, for example `2026-12-24 23:59`. The time is read in your store's time zone, so the timer ends at the same moment for every visitor. Leave it empty for no timer.
- **When the timer ends:** Choose what happens when the countdown reaches zero. Available only when **End date and time** is set.
  - **Hide the announcement** (default): The announcement is removed from the bar. If no announcements are left, the whole bar is hidden.
  - **Show the expired message:** The timer is replaced with the expired message, and the rest of the text stays.
- **Expired message:** Enter the text shown in place of the timer after it ends. Default: "This offer has expired." Available only when **When the timer ends** is set to Show the expired message.

#### Placing the timer in the text

- With `[timer]` in the **Text**, the timer appears in that spot. For example, `Free shipping ends in [timer]` or `Sale: [timer] left — shop now`.
- Without `[timer]`, the timer is shown after the text.
- You can leave the **Text** empty to show only the timer.

#### Good to know

- The countdown works with both the scrolling bar (**Enable animation** on) and the rotating bar on mobile.
- In the theme editor, an expired announcement stays visible even when it is set to hide, so you can still edit it. It is hidden on the live store.
