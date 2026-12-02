# TalkBack accessibility update

- 70 icon-only buttons now have spoken descriptions (new file `app/src/main/res/values/strings_accessibility.xml`, strings start with `a11y_`).
- 100 purely decorative icons are hidden from TalkBack (`importantForAccessibility="no"`), so it does not read useless "unlabeled" items.
- `ViewEditor.java`: palette tabs, edit/close buttons, custom widget button, screen items, fake status bar.
- `PaletteWidget.java`: "Layouts" and "Widgets" are headings, the list has a description.
- `IconBase.java`: each palette widget reads its name and how to add it.
- Layout files changed: 93 files in `app/src/main/res/layout/`.
