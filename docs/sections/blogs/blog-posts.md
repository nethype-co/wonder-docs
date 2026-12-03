---
title: "Blog Posts"
sidebar_label: "Blog Posts"
---

import DocVideo from '@site/src/components/DocVideo';
import SectionMeta from '@site/src/components/SectionMeta';

## What is the Blog Posts section?

<SectionMeta version="v2.4.0" />

The Blog Posts section displays a grid of blog articles with filtering by tags, making it easy for visitors to browse and discover content. Each article card includes an image, tags, date, author, title, excerpt, and a read more button.

![Blog Posts](/img/docs/blog-posts.png)

## Main Settings

### General

- **Show blog title** — Enable this toggle to display the blog name as a heading above the posts grid.

### Articles

<SectionMeta version="v2.6.0" />

- **Article source** — Choose where the posts come from:
  - **Automatic** (default): Shows the latest posts from the selected **Blog**.
  - **Manual**: Shows the articles you pick in **Articles**, in the order you set.
- **Blog** — Select the blog to show posts from. Used when **Article source** is set to Automatic. It also sets where the "View all" button links.
- **Articles** — Pick up to 12 articles to show. Used when **Article source** is set to Manual.
- **Maximum posts to show** — Set how many posts are shown, from 1 to 12 (default: 3).
- **Number of columns on desktop** — Choose 2, 3 (default), or 4 columns.
- **Number of columns on mobile** — Choose 1 (default) or 2 columns.
- **Enable "View all posts" button** — Show a button to the blog when it has more posts than shown. Available only when **Article source** is set to Automatic.

### Tags Navigation

- **Show tags filter** — Enable this toggle to display a row of tag buttons above the posts, allowing visitors to filter articles by category.
- **Tag style** — Choose between Primary and Secondary visual styles for the tag filter buttons.
- **Tag text style** — Choose between Body and Button text styling for the tag filter labels.
- **Desktop placement** — Set the horizontal alignment of the tag filter row on desktop — Left or Center.
- **Active background color** — Set the background color of the currently selected tag button.
- **Active text color** — Set the text color of the currently selected tag button. The Transparent value inherits from global settings by default.

### Blog Post Card

- **Show featured image** — Enable this toggle to display the article's featured image at the top of each card. For best results, use an image with a 2:3 aspect ratio.
- **Show date** — Enable this toggle to display the publication date on each article card.
- **Show author** — Enable this toggle to display the author's name on each article card.
- **Show article tags** — Enable this toggle to display tag labels on each article card.
- **Number of tags** — Set how many tags are shown per article card.
- **Tag text style** — Choose between Body and Button text styling for tags displayed on the cards.
- **Image ratio** — Choose how the featured image is cropped — Adapt to image preserves the original proportions.
- **Column alignment** — Set the horizontal alignment of content within each card — Left or Center.
- **Button Style** — Choose the visual style of the read more button on each card.

### Large Screen Version

- **Heading scale large screen** — Adjust the font size of article titles on large screens.

### Mobile Version

- **Heading scale mobile** — Adjust the font size of article titles on mobile devices.

### Section Spacing

- **Distance from the top** — Adjust the spacing above the section.
- **Distance from the bottom** — Adjust the spacing below the section.
- **Show custom mobile spacing** — Enable this toggle to set custom spacing values specifically for mobile devices.
- **Distance from the top mobile** — Adjust the spacing above the section on mobile devices. Applied only when Show custom mobile spacing is enabled.
- **Distance from the bottom mobile** — Adjust the spacing below the section on mobile devices. Applied only when Show custom mobile spacing is enabled.

## How to Set Up the Blog Posts

<DocVideo src="/img/docs/blog-posts.webm" controls playsInline muted loop style={{width: "100%", marginBottom: "20px", borderRadius: "8px"}} />
