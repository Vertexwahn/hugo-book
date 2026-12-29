---
weight: 55
params:
  bookFigureNumbers: true
---

# Figures

Markdown images can have a visible caption, without a shortcode.

## Setup

By default Hugo wraps an image into a paragraph, where HTML does not allow a figure. Turn this off in your site config

```toml {filename=hugo.toml}
[markup.goldmark.parser]
  wrapStandAloneImageWithinParagraph = false
```

This Hugo setting affects all images that stand alone. Images without a caption are then rendered without the paragraph around them.

> [!NOTE]
> Hugo also treats an image as standing alone if it is the only content of a link or a table cell.

## Syntax

```md
![Alternate text](/placeholder.svg "Caption with **inline** markdown")
{style="width: 50%"}
```

- The title of an image that stands alone becomes its caption.
- The title of an image inside a line of text stays a tooltip.
- The [attributes](https://gohugo.io/content-management/markdown-attributes/) in the second line are optional. They are added to the figure.

## Example

![Placeholder image](/placeholder.svg "Caption with **inline** markdown")
{style="width: 50%"}

## Numbers and References

Set `BookFigureNumbers` in your site config, or `bookFigureNumbers` in the frontmatter of a page, to number the figures

```toml {filename=hugo.toml}
[params]
  BookFigureNumbers = true
```

Use the `figref` shortcode to refer to a figure on the same page by the file name of its image, without the extension

```tpl
{{</* figref "placeholder" */>}} shows a placeholder.
```

{{< figref "placeholder" >}} shows a placeholder.

- The numbers start at 1 on every page.
- A reference can stand before its figure. The build fails if the page has no such figure.
- Set an id in the attributes, like `{#my-figure}`, to refer to a figure by another name than its file name.
- Shortcodes called with `{{</* shortcode */>}}` render their content after the page. Figures inside of them get the last numbers, and only references after the shortcode find them.
