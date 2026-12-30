Import the module in the configuration of the site or module:

```yaml
module:
  imports:
    - path: github.com/faetools/module-html-nodes
```

`html-nodes` parses HTML, and `html-node/render` renders a node with everything in it. This leaves out the headings of a page:

```go-html-template
{{ range partial "html-nodes" .Content }}
	{{ if not (in (slice "h1" "h2" "h3") .Tag) }}
		{{ partial "html-node/render" . }}
	{{ end }}
{{ end }}
```

In a shortcode, `inner-nodes` renders what is between its tags and parses it:

```go-html-template
{{ range partial "inner-nodes" (dict "Inner" .Inner "Page" .Page) }}
	…
{{ end }}
```

Each node is a map with `Tag`, `TagStart`, `TagEnd`, `Data` (its text) and `Children`, as the [reference](docs/reference.md#html-nodes) says.

It is made for the HTML that Markdown becomes, not for any HTML. It warns of what it cannot parse, such as comments, SVG images and scripts with a `<` in them, and code loses its line breaks.
