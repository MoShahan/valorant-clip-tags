# valorant-clip-tags

A local, single-file webpage for tagging Valorant gameplay clips and filtering them by category.

**Description:** Tag local Valorant clips with categories such as Ace, Clutch, Ultimate, Sidearm, SMG, Shotgun, Rifles, and Sniper, then filter the list to see how many clips belong to each category.

## What it does

This project is a small tagging tool for a folder of Valorant videos.

1. Open the page and review the clip list. Every video file in the same folder as `valorant-tags.html` is shown. Supported types are `.mp4`, `.webm`, `.mkv`, `.mov`, `.avi`, `.m4v`, `.wmv`, `.flv`, `.mpeg`, and `.mpg`.
2. If a filename contains a date, the date is shown. If two or more clips share the same date, the time is shown as well, in 12-hour format with AM or PM. Other video files show the filename only. Clips are listed alphabetically. The category header stays visible while you scroll. If the folder has no videos, the page shows an empty state.
3. Watch a clip, then tick every category that applies. One clip can belong to more than one category. The categories, in order, are Ace, Clutch, Ultimate, Sidearm, SMG, Shotgun, Rifles, and Sniper.
4. Use the filter section to see how many clips are in each category, then click one or more categories to list those clips. You can match any selected category or all selected categories.
5. Tags are saved in the browser with `localStorage`, so they stay after you close and reopen the page.
6. If you add or delete videos, reopen the page or click **Scan folder**. If the browser cannot read the folder automatically, choose the same folder that contains `valorant-tags.html`. New clips appear with no tags. Deleted clips are removed. Tags stay on files that are still there.
7. Use **Untagged only** to show clips that still need tags, or **Untag everything** to clear every tag.

## Screenshots

The screenshots below use sample dates only. They are not real clip filenames.

### Assign categories

![Assign categories screen with sample clip dates](screenshots/assign-categories.png)

### Filter by category

![Filter by category screen showing Ace clips](screenshots/filter-by-category.png)

## Local use only

This page is meant to run locally. Hosting it on GitHub Pages or any other website will not work for real use.

The video files stay on your computer. The page reads local filenames, links to local video files, and stores tags in the browser on that same computer. A hosted copy cannot see your local video folder.

## Why everything is in one HTML file

All HTML, CSS, and JavaScript are written in `valorant-tags.html`.

That keeps setup simple: download or copy one page, put it in the clips folder, and open it. If the CSS and JavaScript were split into extra files, you would have to keep those files together and paste more than one file when sharing the project.

## How to use

1. Put `valorant-tags.html` in the same folder as the video clips.
2. Keep the `fonts` folder next to the HTML file if you want the Valorant-style fonts.
3. Open `valorant-tags.html` in Chrome or Edge.
4. The page lists the video files in that folder. If the browser cannot read the folder automatically, click **Scan folder** and choose that same folder.
5. Tick categories for each clip.
6. Use **Untag everything** if you want to clear every tag and start again.

## Files to upload

- `valorant-tags.html`
- `README.md`
- `screenshots/`
- `fonts/` if you want the same fonts shown in the screenshots
