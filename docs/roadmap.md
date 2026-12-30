# Roadmap

Work not yet done in this module.

- **Keep the line breaks of code.** `html-nodes` takes the newlines out of
  `pre` elements like out of any other, so a code block becomes one line.
- **Parse all of HTML.** It leaves these unparsed, with a warning, and the page
  shows a dump of them: comments, elements without an end tag other than `br`,
  `hr`, `img`, `input` and `source`, such as `wbr` and `track`, elements closed
  in their start tag, as in SVG images, and scripts with a `<` in them.
