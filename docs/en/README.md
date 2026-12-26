<div align="center">

<img src="https://raw.githubusercontent.com/sultan-language/sultanc-vscode/main/icons/sultanc-logo.svg" alt="SultanC" width="80">

# pptx

**Makes, reads and changes PowerPoint presentations (.pptx), in Arabic and in other languages**

<img src="https://img.shields.io/badge/license-MIT-blue" alt="MIT">

[العربية](../../README.md) · **English**

</div>

Makes presentations with real layouts, tables and charts that stay editable, and opens the ones that a company has to fill them, change them or search in them. With [docx](https://github.com/supax0/docx) and [xlsx](https://github.com/supax0/xlsx) it covers the files of an office.

## Features

- New presentations in 16:9, 4:3 or a size of your own, with a master, a theme and nine layouts, or from a template of your own
- Opens a file and changes only what you ask for. Parts it does not know, such as comments and unknown extensions, are written again as they were
- Slides: added, removed, moved, copied and hidden, in sections, with notes, a footer, a date and a number
- Text: placeholders and text boxes, paragraphs, bullets and numbering, fonts, sizes, colors of the theme or fixed ones, links, spacing and fit
- Arabic first: presentations, paragraphs, tables, columns and charts from the right, alignment that follows the direction, a font and a language for each script, lists with Arabic letters, and Arabic-Indic digits when asked
- 187 preset shapes, connectors, groups, fills, outlines, shadows and rotation
- PNG, JPEG, GIF and BMP pictures, SVG with a picture for programs that do not draw it, cropping and alternative text. The same picture is stored once
- Tables with merged cells, borders, fills and the styles of PowerPoint
- Column, bar, line, area, pie, doughnut and scatter charts with a workbook of their data inside, so they can be edited in the program
- Transitions, three entrance animations, embedded video and audio
- Document properties, the fonts and colors of the theme, all the text of a presentation, and a search that overlooks Arabic vowel marks
- Error messages in Arabic and English, and limits against archives that expand without end

## Installation

With [Supax](https://github.com/sultan-language/supax), in the project's directory:

```sh
supax add pptx
```

## Modules

| Module | Arabic name | Contents |
|---|---|---|
| `pptx.presentation` | `عروض_باوربوينت.العرض` | The presentation: making, reading, writing, size, direction, layouts and properties |
| `pptx.slides` | `عروض_باوربوينت.الشرائح` | Adding, removing, moving and copying slides, and sections |
| `pptx.slide` | `عروض_باوربوينت.الشريحة` | A slide and its shapes: place, fill, outline, shadow and link |
| `pptx.slide_text` | `عروض_باوربوينت.نص_الشريحة` | The text and the tables of a slide |
| `pptx.slide_shapes` | `عروض_باوربوينت.أشكال_الشريحة` | Adding shapes, connectors, groups, pictures, tables, charts and media |
| `pptx.placeholders` | `عروض_باوربوينت.عناصر_نائبة` | Filling placeholders, and the date, the footer and the number |
| `pptx.notes` | `عروض_باوربوينت.الملاحظات` | Notes |
| `pptx.store` | `عروض_باوربوينت.المخزن` | The pictures, media and charts of the presentation |
| `pptx.theme` | `عروض_باوربوينت.سمة_العرض` | The fonts and colors of the theme |
| `pptx.search` | `عروض_باوربوينت.البحث` | All the text, search and replacement |
| `pptx.paragraph` | `عروض_باوربوينت.فقرة` | Paragraphs, bullets, numbering and fields |
| `pptx.run` | `عروض_باوربوينت.مقطع_نص` | Runs of text and how they look |
| `pptx.text_frame` | `عروض_باوربوينت.إطار_النص` | Margins, fit and columns of a text |
| `pptx.table` | `عروض_باوربوينت.جداول` | Tables, rows and cells |
| `pptx.chart` | `عروض_باوربوينت.مخططات` | Charts and their series |
| `pptx.media` | `عروض_باوربوينت.وسائط` | Stored pictures, video and audio |
| `pptx.look` | `عروض_باوربوينت.مظهر` | Fills, outlines and shadows |
| `pptx.color` | `عروض_باوربوينت.ألوان` | Colors |
| `pptx.preset` | `عروض_باوربوينت.أشكال_جاهزة` | The names of shapes, connectors and placeholders |
| `pptx.links` | `عروض_باوربوينت.روابط` | Links to addresses and slides |
| `pptx.transition` | `عروض_باوربوينت.انتقالات` | Transitions |
| `pptx.animation` | `عروض_باوربوينت.حركات` | Entrance animations |
| `pptx.template` | `عروض_باوربوينت.القالب_المبدئي` | The sizes and the parts of a new presentation |
| `pptx.units` | `عروض_باوربوينت.وحدات_القياس` | Lengths and frames |
| `pptx.error` | `عروض_باوربوينت.أخطاء` | Errors |

## Notes

- Slides count from 0. Lengths are in units of 914400 to the inch, sizes of fonts in hundredths of a point.
- A slide, a layout or a master that was not changed is written byte for byte as it was read.
- A picture or a chart that no slide shows any more leaves the file when a changed slide let go of it.
- The size of a presentation can change, but its shapes and layouts stay at their places.
- Which digits a program draws for the slide number and for numbered lists is a setting of its own. The package writes the kind of the list and the text that is shown until the program updates the field.
- A text that is set to shrink is marked so. The program computes the size when it opens the text for editing.
- The bytes of videos and audio files are not checked. Whether they play is up to the program.
- Not made: SmartArt, equations, 3D, pictures as fills, animations other than the three entrances, layouts for vertical text, and charts with dates or several levels of categories. In a file that has them they stay as they are.
- Comments are kept but neither read nor written. A copied slide does not take them along.
- Slides are not copied from one file to another.
- Encrypted files and the older binary format (.ppt) are refused.

## Dependencies

Installed automatically: [arabic](https://github.com/supax0/arabic), [images](https://github.com/supax0/images), [open_packaging](https://github.com/supax0/open_packaging), [unicode_bidi](https://github.com/supax0/unicode_bidi), [xlsx](https://github.com/supax0/xlsx) and [xml](https://github.com/supax0/xml)

## License

[MIT](../../LICENSE). [NOTICE](../../NOTICE) has the notices of the libraries the package follows
