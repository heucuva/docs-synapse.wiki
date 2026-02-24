# Markdown & HTML Rendering

The `SynapseChat` module provides a full CommonMark-compliant markdown processing pipeline that converts markdown text into UMG widgets.

---

## Pipeline Overview

```
Markdown Text
    │
    ▼
FMarkdownParser          ─── Parses text into an AST (FMarkdownNode tree)
    │
    ▼
FMarkdownRenderer        ─── Converts AST to output format
    │
    ├── RenderToHtml()       ─── HTML string output
    ├── RenderToRichText()   ─── UE RichText markup
    ├── RenderToPlainText()  ─── Plain text output
    └── RenderToMarkdown()   ─── Normalized Markdown output
    │
    ▼
FHtmlParser              ─── Parses HTML string into DOM (FHtmlNode tree)
    │
    ▼
FHtmlWidgetRenderer      ─── Converts DOM to native UMG widgets
    │
    ▼
UMG Widget Tree          ─── Displayed in-game
```

---

## Supported Markdown Features

- **Headings** (H1-H6), **paragraphs**, **line breaks**
- **Inline formatting**: bold, italic, bold-italic, strikethrough, inline code
- **Block elements**: blockquotes, horizontal rules, fenced code blocks (with language hint)
- **Lists**: ordered lists (with correct numbering), unordered lists (nested), task lists (checkboxes)
- **Tables**: with headers, alignment, and alternating row colors
- **Links** and **images** (URL-based loading)
- **HTML passthrough**: raw HTML in markdown is preserved and rendered

---

## HTML Widget Rendering

The `FHtmlWidgetRenderer` converts HTML DOM trees into native UMG widgets, supporting:

- **Text formatting**: `<b>`, `<i>`, `<u>`, `<s>`, `<code>`, `<mark>`, `<sub>`, `<sup>`, `<em>`, `<strong>`
- **Block elements**: `<p>`, `<h1>`-`<h6>`, `<blockquote>`, `<pre>`, `<hr>`, `<div>`
- **Lists**: `<ol>`, `<ul>`, `<li>` with proper nesting and task list checkboxes
- **Tables**: `<table>`, `<thead>`, `<tbody>`, `<tr>`, `<th>`, `<td>` with styling
- **Links**: `<a href>` with clickable text via `SHyperlinkRichTextDecorator`
- **Images**: `<img>` with async URL loading
- **Form elements**: `<select>`, `<input>`, `<button>`, `<textarea>` (visual representation)
- **Selectable text**: Full cross-widget text selection with `USelectableRichText` and `FTextSelectionCoordinator`

---

## Configurable Styling

The `FHtmlRenderConfig` and `FSynapseStylesheet` provide comprehensive theming:

```cpp
FHtmlRenderConfig Config;

// Colors
Config.GetTextColor();              // Base text color
Config.GetBackgroundColor();        // Background
Config.GetCodeBlockBackground();    // Code block background
Config.GetInlineCodeBackground();   // Inline code background
Config.GetBlockquoteBorderColor();  // Blockquote accent
Config.GetLinkColor();              // Hyperlink color
Config.GetTableHeaderBackground();  // Table header background
Config.GetTableRowAltBackground();  // Alternating row color

// Typography
Config.GetBaseFontSize();           // Base font size
Config.GetH1FontSize();             // ... through GetH6FontSize()
Config.GetCodeFontSize();           // Monospace font size
Config.GetLineHeight();             // Line height multiplier

// Spacing
Config.GetBlockSpacing();           // Between block elements
Config.GetListIndent();             // List indentation
Config.GetCodeBlockPadding();       // Code block padding
Config.GetTableCellPaddingVertical();
Config.GetTableCellPaddingHorizontal();
```

---

## Custom Code Block Renderers

Register custom renderers for specific code block languages:

```cpp
// Implement ICodeBlockRenderer
class FMyPythonRenderer : public ICodeBlockRenderer
{
public:
    virtual bool CanRender(const FString& Language) const override
    {
        return Language == TEXT("python");
    }
    
    virtual UWidget* Render(const FString& Code, const FString& Language,
        UWidgetTree* WidgetTree, const FHtmlRenderConfig& Config) override
    {
        // Create custom widget with syntax highlighting, etc.
    }
};

// Register with the global registry
FCodeBlockRendererRegistry::Get().Register(MakeShared<FMyPythonRenderer>());
```

---

## Key Classes

| Class | Description |
|-------|-------------|
| `FMarkdownParser` | CommonMark-compliant markdown → AST parser |
| `FMarkdownRenderer` | AST → multiple output format renderer |
| `FHtmlParser` | HTML string → DOM tree parser |
| `FHtmlWidgetRenderer` | DOM → UMG widget renderer |
| `USelectableMarkdownWidget` | Markdown content display with selection and copy support |
| `USelectableRichText` | Rich text with selection and copy |
| `FHtmlRenderConfig` | Styling and theming configuration |
| `FSynapseStylesheet` | Stylesheet definitions |
| `ICodeBlockRenderer` | Interface for custom code block renderers |
| `FCodeBlockRendererRegistry` | Global registry for code block renderers |

---

## See Also

- [Chat UI](Chat-UI) — Chat widgets that use the rendering pipeline
- [Editor](Editor) — Editor utilities with markdown rendering
