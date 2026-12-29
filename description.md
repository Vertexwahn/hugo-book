<!-- claude-projects-attribution: {"github_login":"Vertexwahn"} -->
_Requested by **Vertexwahn** · [project thread](https://claude.ai/code/project/chan_01FSbwssvE1t7pMGp7NbEVSH?thread=cmsg_01FSbwssvE1t7pMGp7NbEVSHWNTnJASif7yDiVwGhJF9tm)_

At the moment the title of a Markdown image is only shown as a tooltip. With this change it can be a visible caption, optionally with a number that the text can refer to. Both are off by default and need no new CSS.

### Caption

```md
![Placeholder image](/placeholder.svg "Caption with **inline** markdown")
```

<img width="400" alt="The image with its title as a caption below it" src="https://raw.githubusercontent.com/Vertexwahn/hugo-book/f20da8e556faf3565b275fc8c33e6c8f816ff3d7/caption.png">

Captions need this Hugo setting in the site config, because by default Hugo wraps an image into a paragraph, where HTML does not allow a `<figure>`:

```toml
[markup.goldmark.parser]
  wrapStandAloneImageWithinParagraph = false
```

### Numbered caption

```md
{{< figref "placeholder" >}} shows a placeholder.

![Placeholder image](/placeholder.svg "Caption with **inline** markdown")
```

<img width="400" alt="The sentence Figure 1 shows a placeholder, and below it the image with the caption Figure 1: Caption with inline markdown" src="https://raw.githubusercontent.com/Vertexwahn/hugo-book/f20da8e556faf3565b275fc8c33e6c8f816ff3d7/numbered-caption.png">

Numbers also need this new parameter. It can be set for a single page too, as `bookFigureNumbers` in the front matter:

```toml
[params]
  BookFigureNumbers = true
```

`figref` is a new shortcode for references. It takes the file name of the image without its extension, or an id that is set with `{#my-figure}`. It can stand before its figure, and the build fails if the page has no such figure.

### No caption (old behavior)

An image without a title has no caption:

```md
![Placeholder image](/placeholder.svg)
```

<img width="400" alt="The image without a caption" src="https://raw.githubusercontent.com/Vertexwahn/hugo-book/f20da8e556faf3565b275fc8c33e6c8f816ff3d7/no-caption.png">

Without the Hugo setting nothing changes, so a title is still a tooltip:

```md
![Placeholder image](/placeholder.svg "Caption with **inline** markdown")
```

<img width="400" alt="The image without a caption, and its title as a tooltip that shows the raw Markdown" src="https://raw.githubusercontent.com/Vertexwahn/hugo-book/f20da8e556faf3565b275fc8c33e6c8f816ff3d7/tooltip.png">

### Details

- **Existing sites:** sites that already set `wrapStandAloneImageWithinParagraph` to `false` will see their image titles as captions.
- **Hugo's `figure` shortcode** can show captions too, but then the image is no longer plain Markdown, so GitHub and Markdown editors do not display it.
- **Attributes:** with the Hugo setting, Markdown attributes like `{style="width: 50%"}` are passed to the image hook, so the hook now renders them.
- **Limits:** Hugo renders shortcodes separately from the page. That is why `figref` only works outside of other shortcodes, and why figures inside of nested shortcodes like tabs are not numbered in reading order. The docs mention both.
- **Translations:** the word "Figure" comes from `i18n`, for now in English and German.
- **Docs:** there is a new page "Figures", a section in "Configuration" and a row in the parameters of "Pages". Both example configs contain the two settings. The docs of the `image` shortcode described `title` as a caption, but it is a tooltip, so I corrected that line.

<details>
<summary>Screenshot of the new page "Figures"</summary>

<img alt="The new documentation page with the sections Setup, Captions, Numbers and References, and Example" src="https://raw.githubusercontent.com/Vertexwahn/hugo-book/f20da8e556faf3565b275fc8c33e6c8f816ff3d7/figures-page.png">

</details>

Tested with Hugo 0.173.2 and 0.158.0:

- The example site of `main` with the new templates is byte-identical to the one before.
- The example site of this branch only differs in the documentation listed above.
- References work before and after their figure, with file names and with own ids, also after edits in the live preview. Figures inside of `details`, `columns`, `steps`, `hint` and `tabs` get a number. An unknown figure and an id that is used twice stop the build with an error.

---
🤖 Generated with [Claude Code](https://claude.com/claude-code)

https://claude.ai/code/session_01WAS1LoGVy8Wj2R7NwFrqHL
