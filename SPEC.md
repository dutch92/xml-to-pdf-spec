# PDF XML Document Specification v1 Draft

Status: draft  
Date: 2026-06-12  
Goal: define an XML model for PDF-like paged documents that is independent of programming language and any specific PDF rendering engine.

## 1. Introduction

This specification defines a declarative XML document structure from which a conforming layout engine can produce PDF or another paged output format.

The XML document does not describe drawing commands. It describes the logical structure of a document: pages, page areas, flow elements, positioned layers, resources, styles, fragmentation rules, and error handling rules.

The specification is designed for portable implementation. The same XML structure should be interpreted consistently by different implementations within the rules defined by this document.

## 2. Conformance Language

The key words `MUST`, `MUST NOT`, `REQUIRED`, `SHALL`, `SHALL NOT`, `SHOULD`, `SHOULD NOT`, `RECOMMENDED`, `MAY`, and `OPTIONAL` are to be interpreted in the style of RFC 2119.

In this document:

- `MUST` indicates a mandatory requirement.
- `SHOULD` indicates recommended behavior that may be violated only for a justified reason.
- `MAY` indicates permitted but optional behavior.

## 3. Processing Model

Conforming implementation MUST process a document in the following conceptual order:

1. Parse XML.
2. Build a preliminary XML document tree.
3. Validate namespaces, version, extension declarations and top-level structure.
4. Resolve extension declarations and activate fallbacks where needed.
5. Build the effective document tree after fallback replacement.
6. Validate the effective document grammar.
7. Resolve resources.
8. Resolve styles and inherited properties.
9. Build the logical layout tree.
10. Layout each logical `Page` into one or more physical pages.
11. Render physical pages to the target output format.

The effective document tree is the document tree after unsupported optional extension elements have been replaced by activated `Fallback` content or ignored according to the extension rules.

Validation of element content models MUST be performed against the effective document tree.

A conforming implementation MUST stop processing at the first fatal error.

A conforming implementation MUST NOT produce a successful output document after a fatal error.

## 4. Document Structure

`Document` is the root element.

```xml
<Document
  xmlns="urn:pdfxml:spec:1.0"
  version="1.0"
  lang="ru-RU"
  fontFamily="Inter"
  fontSize="10pt"
>
  <Metadata>...</Metadata>
  <Extensions>...</Extensions>
  <Resources>...</Resources>
  <Styles>...</Styles>
  <Page size="A4">...</Page>
</Document>
```

Rules:

- A `Document` MUST be the root element.
- A `Document` MUST declare `version`.
- A `Document` MUST contain at least one `Page`.
- A `Document` MAY contain `Metadata`, `Extensions`, `Resources`, `Styles`, and one or more `Page` elements.
- A `Document` MUST NOT directly contain flow elements.
- Top-level children MUST follow the `Document` content model order.

Content model:

```text
Document = Metadata?, Extensions?, Resources?, Styles?, Page+
```

## 5. Core Terminology

### Logical Page

A `Page` element in XML defines a logical page context.

A logical page is not necessarily equal to one physical output page. If its flow content overflows, the layout engine MUST create additional physical pages for that logical page.

### Physical Page

A physical page is an actual page in the rendered output document.

One logical `Page` MAY produce one or more physical pages.

### Page Fragment

A page fragment is the portion of a logical `Page` rendered on a single physical page.

### Flow

Flow is the ordered content stream that participates in automatic pagination and fragmentation.

In v1, flow is a conceptual model, not an XML element. `Body` is the primary flow container of a `Page`.

### Fragmentainer

A fragmentainer is a finite rectangular layout area that receives flow content during pagination or column layout.

Examples of fragmentainers:

- Body flow area on a physical page.
- Column area inside `Columns`.
- Continuation of a column area on a following physical page.
- Internal flow area of a fragmentable container.

### Fragment

A fragment is a portion of a flow element placed into one fragmentainer.

### Fragmentation

Fragmentation is the process of splitting flow content into fragments across fragmentainers.

## 6. Page Model

`Page` defines page geometry, static page areas and the flow area.

```xml
<Page
  id="main"
  size="A4"
  orientation="portrait"
  margin="20mm"
  headerGap="5mm"
  footerGap="5mm"
>
  <Underlay>...</Underlay>
  <Header height="15mm">...</Header>
  <Body>
    <Paragraph>...</Paragraph>
  </Body>
  <Footer height="12mm">...</Footer>
  <Overlay>...</Overlay>
</Page>
```

Rules:

- A `Page` MUST define either `size` or both `width` and `height`.
- A `Page` MUST NOT define `size` together with `width` or `height`.
- `orientation` MAY be used only with named page sizes.
- If `orientation` is omitted, `portrait` MUST be used.
- `width` and `height` MUST use absolute length units.
- `Page` MUST support page margin shorthand through `margin`.
- `Page` MUST support individual page margin properties: `marginTop`, `marginRight`, `marginBottom`, and `marginLeft`.
- Individual page margin properties MUST override the corresponding side resolved from the `margin` shorthand.
- Automatic pagination MUST NOT move flow content across logical `Page` boundaries.
- A `Page` MAY omit `Body` only when the page has no body flow content.
- A `Page` MUST NOT contain more than one `Body`.
- Flow content for a `Page` MUST appear inside `Body`.
- `Page` children MUST follow the `Page` content model order.

Named page sizes for v1:

- `A0`, `A1`, `A2`, `A3`, `A4`, `A5`
- `Letter`
- `Legal`

Content model:

```text
Page = Underlay*, Header?, Body?, Footer?, Overlay*
```

If `Body` is absent, the logical `Page` produces exactly one physical page unless a future version defines another mechanism.

### Page Areas

The physical page geometry consists of:

- Page Box
- Page Content Rectangle
- Header Area
- Body Area
- Footer Area

Rules:

- Page Content Rectangle is Page Box minus page margins.
- Body Area is Page Content Rectangle minus `Header` height and `headerGap` when `Header` is present, and minus `Footer` height and `footerGap` when `Footer` is present.
- `Header` and `Footer` MUST have explicit `height` when present.
- `Header` and `Footer` heights MUST use absolute length units.
- `Header` and `Footer` MUST repeat on every physical page generated from the logical `Page`.
- `Header` and `Footer` MUST NOT participate in body flow pagination.
- `headerGap` and `footerGap` MUST use absolute length units.
- If `Header` is absent, `headerGap` MUST NOT reduce Body Area.
- If `Footer` is absent, `footerGap` MUST NOT reduce Body Area.
- If header height, footer height and gaps exceed the Page Content Rectangle height, the implementation MUST report `PAGE_GEOMETRY_ERROR`.

`Header` and `Footer` are static local flow containers.

Content model:

```text
Header = StaticFlowElement*
Footer = StaticFlowElement*
```

`Header` and `Footer` content MUST be laid out independently within their own fixed-height areas and MUST NOT create additional physical pages.

## 7. Positioned Layers

`Underlay` and `Overlay` are positioned page layers.

```xml
<Underlay scope="each-page" coordinateSpace="page">
  <Position x="40mm" y="120mm">
    <Paragraph opacity="0.08">DRAFT</Paragraph>
  </Position>
</Underlay>

<Overlay scope="first-page" coordinateSpace="body">
  <Position x="120mm" y="180mm" width="50mm">
    <Image src="#stamp" width="35mm" height="35mm" fit="contain" />
    <Paragraph fontSize="8pt" textAlign="center">Approved</Paragraph>
  </Position>
</Overlay>
```

Rules:

- `Underlay` and `Overlay` MUST be allowed only as direct children of `Page`.
- `Underlay` and `Overlay` MUST NOT participate in pagination.
- `Underlay` and `Overlay` content MUST NOT affect body flow layout.
- `Underlay` and `Overlay` MAY visually overlap `Header`, `Body`, `Footer`, or each other.

Content model:

```text
Underlay = Position*
Overlay = Position*
```

Rendering order:

1. Page background
2. `Underlay`
3. `Header`
4. `Body`
5. `Footer`
6. `Overlay`

### Positioned Layer Scope

`scope` values:

- `each-page`
- `first-page`
- `last-page`

Default:

```text
scope = each-page
```

Rules:

- `each-page` MUST render the layer on every physical page generated from the logical `Page`.
- `first-page` MUST render the layer only on the first physical page generated from the logical `Page`.
- `last-page` MUST render the layer only on the last physical page generated from the logical `Page`.
- An implementation MAY defer rendering of `last-page` positioned layers until pagination is complete.
- Implementations that stream output MUST either use a two-pass layout process or buffer the final physical page to correctly render `last-page` positioned layers.

### Coordinate Spaces

`coordinateSpace` values:

- `page`
- `content`
- `body`

Default:

```text
coordinateSpace = page
```

Rules:

- `page` origin is the top-left corner of the Page Box.
- `content` origin is the top-left corner of the Page Content Rectangle.
- `body` origin is the top-left corner of the Body Area.
- Positive x goes right.
- Positive y goes down.
- Coordinates MUST use absolute length units.

### Position

`Position` is a positioned layer container.

```xml
<Position x="20mm" y="20mm" width="60mm" height="30mm" overflow="visible">
  <Paragraph>Positioned content</Paragraph>
</Position>
```

Rules:

- `Position` MUST be a direct child of `Underlay` or `Overlay`.
- `Position` MUST define `x` and `y`.
- `Position` MAY define `width` and `height`.
- `Position` MAY contain one or more compatible children.
- Children of `Position` MUST be laid out in document order using a local flow layout.
- `Position` content MUST NOT create physical pages.
- If `Position` content exceeds available bounds, overflow MUST be handled according to `overflow`.
- If `width` is omitted, the available inline size MUST extend from `x` to the right edge of the selected coordinate space.
- If `height` is omitted or `auto`, the positioned box height MUST be determined by content.
- `overflow` applies only when an explicit `height` is provided or when content exceeds the bottom edge of the selected coordinate space.
- Content outside the selected coordinate space MUST be handled according to `overflow`.

`overflow` values:

- `visible`
- `hidden`
- `error`

Default:

```text
overflow = visible
height = auto
```

Allowed `Position` children in v1:

- `Block`
- `Paragraph`
- `Heading`
- `Image`
- `Table`
- `Spacer`

Content model:

```text
Position = StaticFlowElement+
```

Disallowed `Position` children in v1:

- `Page`
- `Body`
- `Group`
- `Columns`
- `Column`
- `PageBreak`
- `ColumnBreak`
- `Underlay`
- `Overlay`
- `Position`
- `Text`
- `LineBreak`

## 8. Flow Model

`Body` contains ordered flow elements.

```xml
<Body>
  <Heading level="1">Title</Heading>
  <Paragraph>Text...</Paragraph>
</Body>
```

Rules:

- `Body` MUST be the primary flow container of a `Page`.
- `Body` MAY contain zero or more flow elements.
- `Body` flow content MUST participate in automatic pagination.
- Flow elements inside `Body` MUST be laid out in document order unless a later section defines element-specific layout behavior.

Content model:

```text
Body = FlowElement*
```

Minimal v1 flow elements:

- `Group`
- `Block`
- `Paragraph`
- `Heading`
- `Image`
- `Table`
- `Columns`
- `Spacer`
- `PageBreak`

`ColumnBreak` is a column control element. It is valid only in automatic column flow mode.

`Text` and `LineBreak` are inline elements, not flow elements.

Static local flow elements:

- `Block`
- `Paragraph`
- `Heading`
- `Image`
- `Table`
- `Spacer`

Static local flow elements are allowed in fixed page areas and positioned layer containers. They use local flow layout and MUST NOT create physical pages.

## 9. Group and Block

### Group

`Group` is a non-rendering flow container.

It is used to express layout relationship between multiple flow elements.

```xml
<Group keepTogether="true">
  <Heading level="2">Payment Terms</Heading>
  <Paragraph>Payment must be completed...</Paragraph>
</Group>
```

Rules:

- `Group` MUST NOT generate a visual box.
- `Group` MUST NOT have box properties such as `margin`, `padding`, `border`, `background`, `width`, or `height`.
- `Group` MAY define fragmentation behavior.
- If `keepTogether="true"`, the layout engine MUST first attempt to place all child flow elements within the same physical page.
- `Group` MAY contain zero or more flow elements.

Content model:

```text
Group = FlowElement*
```

### Block

`Block` is a rendering flow container.

```xml
<Block padding="6mm" border="1pt solid #ddd" background="#f8f8f8">
  <Paragraph>Important note...</Paragraph>
</Block>
```

Rules:

- `Block` MUST generate a rectangular layout box.
- `Block` MAY contain flow elements.
- `Block` MAY define box properties.
- `Block` MAY fragment between child flow elements when its `split` value permits fragmentation.

Content model:

```text
Block = FlowElement*
```

Summary:

```text
Group = non-rendering flow container.
Block = rendering flow container.
```

## 10. Fragmentation Model

Common flow attributes:

```xml
<Paragraph
  split="auto"
  keepWithNext="false"
  breakBefore="auto"
  breakAfter="auto"
/>
```

### split

`split` values:

- `auto`
- `avoid`
- `never`

Rules:

- `split="auto"` means the element MAY be fragmented at its permitted break points.
- `split="avoid"` means the layout engine SHOULD first try to keep the element unfragmented.
- `split="never"` means the element MUST NOT be fragmented.
- If an element with `split="never"` does not fit in an empty fragmentainer, the implementation MUST report `LAYOUT_OVERFLOW_ERROR`.

Element-specific permitted break points:

- `Paragraph`: line boundaries.
- `Heading`: no internal break points by default.
- `Image`: no internal break points by default.
- `Spacer`: depends on `overflow`.
- `Table`: row boundaries by default.
- `Block`: between child flow elements and inside children if allowed.
- `Group`: between child flow elements only if its keep constraints cannot be satisfied and `split != never`.
- `Columns` automatic mode: column and page fragment boundaries.
- `Columns` explicit mode: independently inside each `Column` flow.

### Constraint Priority

When pagination constraints conflict, implementations MUST resolve them using the following priority order:

1. Document validity and page geometry constraints.
2. Explicit breaks: `PageBreak`, `ColumnBreak`, `breakBefore`, and `breakAfter`.
3. Hard fragmentation constraints: `split="never"` and atomic elements with no internal break points.
4. Context validity constraints, such as column breaks only in automatic column flow mode.
5. Keep constraints: `keepTogether` and `keepWithNext`.
6. `widows` and `orphans`.
7. Soft fragmentation preferences: `split="avoid"` and `breakBefore="avoid"` or `breakAfter="avoid"`.
8. Column balancing preferences.

Higher-priority constraints MUST be honored before lower-priority constraints.

Lower-priority constraints MAY be violated when honoring them would violate a higher-priority constraint or make layout impossible.

### keepWithNext

`keepWithNext` links a flow element to its immediately following sibling.

Rules:

- `keepWithNext` MUST apply only to the immediately following sibling flow element in the same flow container.
- `keepWithNext` MUST NOT cross `Body`, `Group`, `Block`, `Columns`, `Column`, `Table`, `Row`, `Cell`, or logical `Page` boundaries.
- Explicit breaks MUST take precedence over `keepWithNext`.
- If an element with `keepWithNext="true"` fits but the next sibling does not, the layout engine SHOULD attempt to move both to the next fragmentainer.

### breakBefore and breakAfter

Values:

- `auto`
- `page`
- `column`
- `avoid`

Rules:

- `breakBefore="page"` MUST start the element on the next physical page.
- `breakAfter="page"` MUST start the following element on the next physical page.
- `breakBefore="column"` and `breakAfter="column"` are valid only in a `Columns` automatic flow context.
- `breakBefore="avoid"` means the layout engine SHOULD avoid a fragmentation break immediately before the element.
- `breakAfter="avoid"` means the layout engine SHOULD avoid a fragmentation break immediately after the element.
- If a column break is requested outside a column context, the implementation MUST report `DOCUMENT_VALIDATION_ERROR`.

### PageBreak

```xml
<PageBreak />
```

Rules:

- `PageBreak` MUST be valid inside flow containers.
- `PageBreak` MUST terminate the current physical page fragmentainer.
- `PageBreak` inside `Columns` MUST skip remaining columns on the current physical page.
- `PageBreak` MUST NOT generate a box.

### ColumnBreak

```xml
<ColumnBreak />
```

Rules:

- `ColumnBreak` MUST be valid only as a child of `Columns` in automatic column flow mode.
- `ColumnBreak` MUST terminate the current Column Area and continue layout in the next Column Area.
- If the current Column Area is the last column on a physical page, `ColumnBreak` MUST continue in the first Column Area of the next physical page.
- `ColumnBreak` MUST NOT generate a box.

## 11. Columns

`Columns` is a flow element that creates a column set inside the parent flow.

```xml
<Columns count="2" gap="8mm" balance="page">
  <Paragraph>First paragraph...</Paragraph>
  <ColumnBreak />
  <Paragraph>Second column paragraph...</Paragraph>
</Columns>
```

Rules:

- `Columns` MUST define `count`.
- `count` MUST be a positive integer.
- `Columns` MUST partition its available inline size into equal-width Column Areas.
- `gap` MUST use absolute length units.
- `Columns` MUST NOT affect flow elements before or after itself.
- Flow content after `Columns` MUST resume in the parent flow layout mode.

Content model:

```text
Columns = (FlowElement | ColumnBreak)* | Column+
Column = FlowElement*
```

### Automatic Column Flow

In automatic column flow mode, child flow elements form a single ordered flow.

```xml
<Columns count="2" gap="8mm" balance="end">
  <Paragraph>One...</Paragraph>
  <Paragraph>Two...</Paragraph>
</Columns>
```

Rules:

- Child flow elements MUST be distributed in document order.
- `ColumnBreak` MAY be used to force the next flow element into the next column.
- `balance` applies only to automatic column flow mode.

### Explicit Column Grouping

In explicit column grouping mode, each `Column` defines an independent flow.

```xml
<Columns count="2" gap="8mm">
  <Column index="1">
    <Paragraph>Left column...</Paragraph>
  </Column>
  <Column index="2">
    <Paragraph>Right column...</Paragraph>
  </Column>
</Columns>
```

Rules:

- `Columns` MUST use either automatic column flow mode or explicit column grouping mode.
- `Columns` MUST NOT mix direct flow elements and `Column` children.
- In explicit column grouping mode, each `Column` has independent flow.
- In explicit column grouping mode, `balance` MUST be treated as `none`.
- In explicit column grouping mode, each `Column index` MUST be a positive integer.
- In explicit column grouping mode, `Column index` values MUST be unique within the `Columns` element.
- In explicit column grouping mode, the number of `Column` children MUST equal `count`.
- If `Column index` is omitted, columns MUST be assigned indexes by document order starting at `1`.

### balance

Values:

- `none`
- `end`
- `page`

Default:

```text
balance = none
```

Rules:

- `none` MUST fill columns sequentially without balancing.
- `end` SHOULD attempt to balance the final `Columns` fragment.
- `page` SHOULD attempt to balance column heights on each physical page where the `Columns` element appears.

## 12. Text and Inline Content

`Paragraph` and `Heading` MAY contain mixed content.

```xml
<Paragraph>
  Normal text with <Text fontWeight="700">bold text</Text>.
</Paragraph>
```

Allowed inline content in v1:

- character data
- `Text`
- `LineBreak`
- `PageNumber`
- `TotalPages`

Content model:

```text
InlineContent = character data | Text | LineBreak | PageNumber | TotalPages
```

### Text

`Text` is an inline span for overriding inline properties.

```xml
<Text color="#a40000" fontWeight="700">important</Text>
```

Rules:

- `Text` MAY contain mixed inline content.
- Nested `Text` elements MAY override inherited inline properties.

### LineBreak

```xml
<LineBreak />
```

Rules:

- `LineBreak` MUST create a forced line break within the current inline formatting context.
- `LineBreak` MUST work in all whitespace modes.

### PageNumber and TotalPages

`PageNumber` and `TotalPages` are generated inline elements for page numbering.

```xml
<Paragraph>
  Page <PageNumber /> of <TotalPages />
</Paragraph>
```

Rules:

- `PageNumber` MUST render the 1-based number of the current physical page.
- `TotalPages` MUST render the total number of physical pages in the output document.
- `PageNumber` and `TotalPages` MUST be allowed only in inline content.
- An implementation MAY defer rendering of `TotalPages` until pagination is complete.
- Implementations that stream output MUST either use a two-pass layout process or reserve and patch page-numbering output where supported by the target output format.

### Paragraph

`Paragraph` is a rendering flow element containing inline content.

Defaults:

```text
split = auto
widows = 2
orphans = 2
whiteSpace = normal
```

Rules:

- `Paragraph` MUST generate a rectangular box.
- `Paragraph` MAY define margin, padding, border and background.
- `Paragraph` MAY fragment only between generated line boxes when `split="auto"`.
- `Paragraph` MUST NOT split inside a line box.

Content model:

```text
Paragraph = InlineContent*
```

### Heading

`Heading` is a rendering flow element representing a structural heading.

```xml
<Heading level="2">Section</Heading>
```

Defaults:

```text
level = 1
split = never
```

Rules:

- `Heading` MUST generate a rectangular box.
- `Heading` MAY define margin, padding, border and background.
- `Heading` MAY contain the same inline content model as `Paragraph`.
- `Heading` MAY contain multiple line boxes but MUST NOT fragment unless `split` is explicitly set to `auto`.

Content model:

```text
Heading = InlineContent*
```

### whiteSpace

Values:

- `normal`
- `pre`
- `pre-line`
- `pre-wrap`

Rules:

- `normal`: whitespace sequences MUST collapse to a single space; source line breaks MUST be treated as spaces.
- `pre`: whitespace and source line breaks MUST be preserved; automatic soft wrapping MUST NOT occur.
- `pre-line`: spaces and tabs SHOULD collapse as in `normal`; source line breaks MUST be preserved as forced line breaks.
- `pre-wrap`: whitespace and source line breaks MUST be preserved; text MAY wrap at normal soft wrap opportunities.

### widows and orphans

```xml
<Paragraph widows="2" orphans="2">...</Paragraph>
```

Rules:

- `widows` and `orphans` MUST be positive integers.
- `orphans` defines the minimum number of line boxes that SHOULD remain before a fragmentation break.
- `widows` defines the minimum number of line boxes that SHOULD appear after a fragmentation break.
- If honoring `widows` or `orphans` would make layout impossible, the layout engine MAY violate them before violating hard constraints such as `split="never"`.

## 13. Spacer

`Spacer` reserves vertical space in flow but paints no visible content.

```xml
<Spacer height="12mm" overflow="collapse" />
```

Rules:

- `Spacer` MUST NOT render visible content.
- `Spacer` MUST reserve vertical space equal to its `height` in normal flow.
- `height` MUST use absolute length units.

`overflow` values:

- `collapse`
- `split`
- `move`
- `error`

Default:

```text
overflow = collapse
```

Rules:

- `collapse`: if the spacer does not fit, the non-fitting portion SHOULD be discarded.
- `split`: the spacer MAY be split across fragmentainers.
- `move`: the spacer SHOULD move entirely to the next fragmentainer.
- `error`: if the spacer does not fit, the implementation MUST report `LAYOUT_OVERFLOW_ERROR`.

## 14. Box Model

Rendering flow elements generate rectangular boxes.

The box consists of:

1. content box
2. padding box
3. border box
4. margin box

Rules:

- Margins MUST NOT collapse.
- `width="auto"` MUST fill the available inline size of the containing flow area, minus margins, borders and padding.
- `height="auto"` MUST be determined by content.
- If min/max constraints conflict, min constraints MUST win over max constraints.

### Painting Properties

`opacity` controls the opacity of an element and its rendered descendants.

Rules:

- `opacity` MUST be a decimal number from `0` to `1`, inclusive.
- `opacity="0"` means fully transparent.
- `opacity="1"` means fully opaque.
- If `opacity` is omitted, `1` MUST be used.

### Length Units

Absolute length units:

- `mm`
- `cm`
- `in`
- `pt`
- `px`

Conversions:

```text
1in = 25.4mm
1pt = 1/72in
1px = 1/96in
```

Rules:

- `margin`, `padding`, border widths, `gap`, `x`, `y`, and `Spacer height` MUST use absolute length units in v1.
- `width` MAY be `auto`, an absolute length, or a percentage.
- `height` MAY be `auto` or an absolute length.
- Percentages MUST NOT be used for margin, padding, border width, gap, or fixed positioning offsets in v1.

### Shorthand

`margin` and `padding` support CSS-like shorthand.

```xml
<Block margin="10mm" />
<Block margin="10mm 5mm" />
<Block margin="10mm 5mm 8mm" />
<Block margin="10mm 5mm 8mm 2mm" />
```

Rules:

- One value applies to top, right, bottom and left.
- Two values apply to top/bottom and right/left.
- Three values apply to top, right/left and bottom.
- Four values apply to top, right, bottom and left.
- Individual properties such as `marginTop` MUST override shorthand values.

## 15. Images

`Image` MAY be used as a flow element or inside `Position`.

```xml
<Image src="#logo" width="30mm" />
<Image src="images/photo.jpg" width="60mm" height="40mm" fit="cover" />
```

Rules:

- `Image` MUST reference an image resource using `#id` or an implementation-resolvable URI.
- A conforming implementation MUST support `#id` image references.
- Support for external file paths or URLs MAY be implementation-defined.
- `Image split` defaults to `never`.

Sizing rules:

- If `width` and `height` are omitted, the image MUST use its intrinsic dimensions converted to document units.
- If only `width` is specified, `height` MUST be computed from the intrinsic aspect ratio.
- If only `height` is specified, `width` MUST be computed from the intrinsic aspect ratio.
- If both `width` and `height` are specified, image content MUST be fitted into the specified box according to `fit`.

`fit` values:

- `fill`
- `contain`
- `cover`

Rules:

- `fill` MUST scale image content to exactly fill the specified width and height; aspect ratio MAY be distorted.
- `contain` MUST scale image content uniformly so the entire image fits within the box; empty space MAY remain.
- `cover` MUST scale image content uniformly so the box is fully covered; content MAY be clipped.
- `fit` MUST affect rendering only when both `width` and `height` are specified.
- If `fit` is specified while `width` or `height` is omitted, the implementation MUST ignore `fit`.

Default:

```text
fit = fill when both width and height are specified
```

## 16. Tables

```xml
<Table split="auto">
  <TableHeader repeat="true">
    <Row>
      <Cell>Item</Cell>
      <Cell>Qty</Cell>
      <Cell>Total</Cell>
    </Row>
  </TableHeader>

  <TableBody>
    <Row>
      <Cell colSpan="2">Setup fee</Cell>
      <Cell>100</Cell>
    </Row>
  </TableBody>

  <TableFooter repeat="false">
    <Row>
      <Cell colSpan="2">Subtotal</Cell>
      <Cell>100</Cell>
    </Row>
  </TableFooter>
</Table>
```

Rules:

- A `Table` MUST contain exactly one `TableBody`.
- A `Table` MAY contain one `TableHeader` before `TableBody`.
- A `Table` MAY contain one `TableFooter` after `TableBody`.
- `Row` MUST be a child of `TableHeader`, `TableBody`, or `TableFooter`.
- `Cell` MUST be a child of `Row`.
- `Table` MAY fragment between `Row` boundaries by default.
- `Row` is atomic by default.
- `Cell` content MUST be laid out as a nested flow.

Defaults:

```text
Table split = auto
Row split = never
Cell split = auto
TableHeader repeat = true
TableFooter repeat = false
```

Content model:

```text
Table = TableHeader?, TableBody, TableFooter?
TableHeader = Row+
TableBody = Row+
TableFooter = Row+
Row = Cell+
Cell = FlowElement*
```

### Header and Footer Repetition

Rules:

- `TableHeader repeat="true"` MUST repeat the header at the beginning of each table fragment after the first.
- `TableFooter repeat="true"` MUST render the footer at the end of each table fragment where possible.
- If repeated `TableHeader` and `TableFooter` cannot fit together in an empty table fragmentainer, the implementation MUST report `LAYOUT_OVERFLOW_ERROR`.

### colSpan and rowSpan

Rules:

- `Cell` MUST support `colSpan` and `rowSpan` as positive integer attributes.
- `colSpan` affects the table grid in the inline direction and MUST NOT by itself affect fragmentation.
- `rowSpan` defines a Spanned Row Range and MAY affect fragmentation.
- A `Cell` with `rowSpan` greater than 1 defines a Spanned Row Range starting at its owning `Row`.
- A layout engine MUST preserve table grid consistency across fragments.
- If a Spanned Row Range does not fit in the current fragmentainer, the layout engine SHOULD move the whole range to the next fragmentainer when possible.
- If the Spanned Row Range cannot fit in an empty fragmentainer and fragmentation is allowed, the layout engine MAY fragment cells in the range according to their split rules.
- If fragmentation is not allowed, the implementation MUST report `LAYOUT_OVERFLOW_ERROR`.
- `LAYOUT_OVERFLOW_ERROR` caused by table fragmentation SHOULD identify the nearest relevant `Table`, `Row`, and `Cell` location when available.

Important rule:

```text
Cell split="auto" does not by itself permit fragmentation of a Row.
A Cell MAY fragment only when the Row or row group that contains it is allowed to fragment.
```

## 17. Resources

```xml
<Resources>
  <Font id="inter-regular" family="Inter" weight="400" style="normal" src="fonts/Inter-Regular.ttf" />
  <Font id="inter-bold" family="Inter" weight="700" style="normal" src="fonts/Inter-Bold.ttf" />
  <Image id="logo" src="images/logo.png" />
</Resources>
```

Rules:

- Resource `id` MUST be unique within `Document`.
- Resource references MUST use `#id` syntax.
- Element attributes that accept external resources MAY also accept implementation-resolvable URIs when explicitly allowed by the element definition.
- A conforming implementation MUST report `RESOURCE_RESOLUTION_ERROR` when a referenced required resource cannot be resolved.

### Font Resources

Rules:

- A `Font` resource registers a font face.
- Text uses `fontFamily`, `fontWeight`, and `fontStyle` to select a matching font face.
- `fontFamily` MAY contain a comma-separated fallback list.
- When `fontFamily` contains multiple family names, the implementation MUST use the first available family that can provide a matching font face.
- If no matching `Font` resource is found, the implementation MAY use a built-in fallback font unless strict resource behavior is later defined by the implementation or a future version.

### Image Resources

Rules:

- `Image src` MAY be a resource reference using `#id`.
- `Image src` MAY be an implementation-resolvable URI.
- A conforming implementation MUST support `#id` references.
- Support for external URLs MAY be optional.

## 18. Styles and Inheritance

Properties inherit through the XML tree.

```xml
<Document fontFamily="Inter" fontSize="10pt" color="#222222">
  <Page size="A4" fontSize="9pt">
    <Body>
      <Paragraph>Body text</Paragraph>
      <Paragraph color="#cc0000">Red text</Paragraph>
    </Body>
  </Page>
</Document>
```

Rules:

- Inherited properties MUST propagate from an element to its descendants through the XML tree.
- A child element MUST inherit an inherited property from its nearest ancestor that defines that property, unless the child explicitly defines its own value.
- Inheritance MUST follow the document tree, not the rendered page-fragment tree.

Inherited text properties in v1:

- `fontFamily`
- `fontSize`
- `fontWeight`
- `fontStyle`
- `lineHeight`
- `color`
- `textAlign`
- `lang`

### Named Styles

```xml
<Styles>
  <Style
    id="body"
    target="Paragraph"
    fontSize="10pt"
    lineHeight="1.4"
    marginBottom="3mm"
  />

  <Style
    id="warning"
    color="#a40000"
    background="#fff2f2"
    padding="3mm"
  />
</Styles>
```

Usage:

```xml
<Paragraph style="body warning">Important text</Paragraph>
```

Rules:

- `Style id` MUST be unique within `Document`.
- An element MAY reference one or more styles using its `style` attribute.
- The `style` attribute MUST contain a whitespace-separated list of `Style` ids.
- Styles MUST be applied in the order in which they appear in the `style` attribute.
- If multiple styles define the same property, the later referenced style MUST win.
- Element attributes MUST override style properties.
- Inherited properties MUST be resolved before applying directly referenced styles.
- `Style target` MUST be either omitted or equal to the concrete element name to which the style is applied.
- A `Style` MUST NOT target abstract categories such as `FlowElement`, `TextElement`, or `BoxElement` in v1.
- If `target` is omitted, the style MAY be applied to any element that supports all properties defined by the style.
- If `target` is present and does not match the element name, the implementation MUST report `STYLE_VALIDATION_ERROR`.

Style resolution order:

1. initial values
2. inherited values
3. referenced named styles, left to right
4. element attributes

The v1 style model does not include selectors, global CSS cascade, `!important`, media queries, or pseudo-elements.

## 19. Metadata

```xml
<Metadata>
  <Title>Contract</Title>
  <Author>Acme Inc.</Author>
  <Subject>Service Agreement</Subject>
  <Keywords>contract, agreement, pdf</Keywords>
  <Language>ru-RU</Language>
  <CreatedAt>2026-06-12T10:00:00Z</CreatedAt>
  <ModifiedAt>2026-06-12T10:00:00Z</ModifiedAt>
</Metadata>
```

Rules:

- `Metadata` MAY appear at most once.
- Metadata fields MAY appear at most once.
- `Metadata` MUST NOT affect layout.
- `Metadata/Language` is descriptive output metadata.
- If `Metadata/Language` is absent, an implementation MAY use `Document lang` as output metadata language.

`lang` is an inherited document property:

- `lang` MAY appear on `Document`, `Page`, flow containers, and text-bearing elements.
- `lang` MAY affect line breaking, hyphenation, glyph selection, shaping, and bidirectional text behavior.

## 20. XML Namespaces and Extensions

The specification defines a core namespace:

```text
urn:pdfxml:spec:1.0
```

Documents MAY use extension namespaces.

```xml
<Document
  xmlns="urn:pdfxml:spec:1.0"
  xmlns:acme="urn:acme:pdfxml:extensions"
  version="1.0"
>
  <Extensions>
    <Extension namespace="urn:acme:pdfxml:extensions" required="false" />
  </Extensions>

  <Page size="A4">
    <Body>
      <acme:Barcode value="12345">
        <Fallback>
          <Paragraph>Barcode: 12345</Paragraph>
        </Fallback>
      </acme:Barcode>
    </Body>
  </Page>
</Document>
```

Rules:

- Core elements and attributes belong to the core namespace.
- Unknown elements or attributes in the core namespace MUST cause `DOCUMENT_VALIDATION_ERROR`.
- Elements and attributes from non-core namespaces are extension elements or extension attributes.
- Supported extension elements MAY extend core content models only in positions explicitly defined by the extension implementation.
- Extension support requirements MUST be declared only in the `Extensions` section.
- An extension element or extension attribute MUST NOT define its own required flag.
- Any non-core namespace used in document content MUST be declared in `Extensions`.
- If a non-core namespace is used but not declared in `Extensions`, the implementation MUST report `DOCUMENT_VALIDATION_ERROR`.
- XML namespace declarations are not sufficient to declare document-level extension requirements.

### Extension Declaration

```xml
<Extensions>
  <Extension namespace="urn:acme:pdfxml:extensions" required="false" />
</Extensions>
```

Rules:

- If an extension namespace is declared as `required="true"` and the implementation does not support it, the implementation MUST stop with `UNSUPPORTED_REQUIRED_FEATURE`.
- If an extension namespace is declared as `required="false"` and the implementation does not support it, the implementation MUST use `Fallback` content when present.
- If an unsupported optional extension element has no `Fallback`, the implementation MUST ignore the element.
- Unsupported extension attributes in optional extension namespaces MUST be ignored.
- Unsupported extension attributes MUST NOT alter core layout behavior unless the implementation supports that extension namespace.

### Fallback

`Fallback` is a core element used to provide replacement content for unsupported extension elements.

```xml
<acme:Barcode value="12345">
  <Fallback>
    <Paragraph>Barcode: 12345</Paragraph>
  </Fallback>
</acme:Barcode>
```

Rules:

- `Fallback` MUST be allowed only as a child of an extension element.
- If an implementation does not support an extension element and the extension namespace is not required, the implementation MUST use the element's `Fallback` content when present.
- If an unsupported required extension element is encountered, the implementation MUST stop with `UNSUPPORTED_REQUIRED_FEATURE`, even if `Fallback` is present.
- An implementation that supports the extension element MUST ignore its `Fallback` for rendering and layout.
- `Fallback` itself MUST NOT be rendered directly unless activated as replacement content.
- When `Fallback` is activated, its child content MUST be processed as if it replaced the unsupported extension element at the same position in the document tree.
- Activated `Fallback` content MUST inherit properties from the parent context of the unsupported extension element.
- `Fallback` MUST NOT create an additional layout box or inheritance boundary.
- `Fallback` content MUST be valid in the position occupied by the extension element.

## 21. Errors

Fatal error categories:

- `XML_SYNTAX_ERROR`
- `DOCUMENT_VALIDATION_ERROR`
- `STYLE_VALIDATION_ERROR`
- `RESOURCE_RESOLUTION_ERROR`
- `PAGE_GEOMETRY_ERROR`
- `LAYOUT_OVERFLOW_ERROR`
- `UNSUPPORTED_REQUIRED_FEATURE`

Rules:

- A conforming implementation MUST stop processing at the first fatal error.
- A conforming implementation MUST NOT produce successful output after a fatal error.
- A conforming implementation MUST expose error category, error code, and location when available.
- Warnings MAY be exposed by implementations, but warnings MUST NOT change the conformance result.

Recommended error shape:

```text
category: PAGE_GEOMETRY_ERROR
code: HEADER_FOOTER_EXCEED_PAGE
location: /Document/Page[1]
message: Header, footer, and gaps exceed available page content height.
```

## 22. Complete Example

```xml
<Document
  xmlns="urn:pdfxml:spec:1.0"
  xmlns:acme="urn:acme:pdfxml:extensions"
  version="1.0"
  lang="ru-RU"
  fontFamily="Inter"
  fontSize="10pt"
>
  <Metadata>
    <Title>Invoice</Title>
    <Author>Acme Inc.</Author>
    <Language>ru-RU</Language>
  </Metadata>

  <Extensions>
    <Extension namespace="urn:acme:pdfxml:extensions" required="false" />
  </Extensions>

  <Resources>
    <Font id="inter-regular" family="Inter" weight="400" style="normal" src="fonts/Inter-Regular.ttf" />
    <Font id="inter-bold" family="Inter" weight="700" style="normal" src="fonts/Inter-Bold.ttf" />
    <Image id="logo" src="images/logo.png" />
    <Image id="stamp" src="images/stamp.png" />
  </Resources>

  <Styles>
    <Style id="body" target="Paragraph" fontSize="10pt" lineHeight="1.4" marginBottom="3mm" />
    <Style id="h1" target="Heading" fontSize="18pt" fontWeight="700" marginBottom="6mm" />
  </Styles>

  <Page size="A4" margin="20mm" headerGap="5mm" footerGap="5mm">
    <Underlay scope="each-page" coordinateSpace="page">
      <Position x="45mm" y="130mm">
        <Paragraph fontSize="48pt" opacity="0.08">DRAFT</Paragraph>
      </Position>
    </Underlay>

    <Header height="15mm">
      <Image src="#logo" width="30mm" />
    </Header>

    <Body>
      <Heading style="h1" keepWithNext="true">Invoice #123</Heading>

      <Group keepTogether="true">
        <Paragraph style="body">Customer details</Paragraph>
        <Block padding="4mm" border="0.5pt solid #cccccc">
          <Paragraph style="body">Acme Customer LLC</Paragraph>
        </Block>
      </Group>

      <Columns count="2" gap="8mm" balance="end">
        <Paragraph style="body">Left and right column content starts here.</Paragraph>
        <ColumnBreak />
        <Paragraph style="body">This paragraph starts in the next column.</Paragraph>
      </Columns>

      <Table>
        <TableHeader repeat="true">
          <Row>
            <Cell>Item</Cell>
            <Cell>Qty</Cell>
            <Cell>Total</Cell>
          </Row>
        </TableHeader>

        <TableBody>
          <Row>
            <Cell colSpan="2">Setup fee</Cell>
            <Cell>100</Cell>
          </Row>
        </TableBody>

        <TableFooter repeat="false">
          <Row>
            <Cell colSpan="2">Subtotal</Cell>
            <Cell>100</Cell>
          </Row>
        </TableFooter>
      </Table>

      <acme:Barcode value="12345">
        <Fallback>
          <Paragraph style="body">Barcode: 12345</Paragraph>
        </Fallback>
      </acme:Barcode>
    </Body>

    <Footer height="12mm">
      <Paragraph fontSize="8pt" textAlign="center">Page <PageNumber /> of <TotalPages /></Paragraph>
    </Footer>

    <Overlay scope="last-page" coordinateSpace="body">
      <Position x="120mm" y="180mm" width="50mm">
        <Image src="#stamp" width="35mm" height="35mm" fit="contain" />
        <Paragraph fontSize="8pt" textAlign="center">Approved</Paragraph>
      </Position>
    </Overlay>
  </Page>
</Document>
```

## 23. Open Questions for Later Drafts

These topics are intentionally not fully specified in this draft:

- Exact border grammar.
- Exact color grammar beyond common hex notation.
- Full text shaping requirements.
- Hyphenation behavior.
- Bidirectional text algorithm requirements.
- Table column width algorithm.
- Cell padding and border conflict rules.
- Strict resource mode.
- Variables or constants for reusable values.
- Accessibility metadata and tagged PDF structure.
- Output format requirements beyond PDF-like paged rendering.
