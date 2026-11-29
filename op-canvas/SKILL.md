---
name: op-canvas
description: Creating and managing canvas nodes in OP App — tables, charts, and text. Use this skill when you need to place data on the canvas, create visualizations, add annotations, or manage canvas layout and positioning.
---

# OP App Canvas Operations

Create interactive visualizations and content on the OP App canvas using MCP tools.

## Available Tools

### `create_table(variable_name, title)`
Show a DataFrame as an interactive table on the canvas.

- `variable_name`: name of a DataFrame in the current namespace
- `title`: display title for the table header
- Position is auto-calculated: nodes flow in creation order inside the visible area (see Positioning)

**Workflow:**
1. Use `run_code` to create/transform a DataFrame
2. Use `create_table` to show it on canvas

```
# Example: show a summary table
run_code: sales_by_region = df.groupby('region')['revenue'].sum().reset_index()
create_table: variable_name="sales_by_region", title="Revenue by Region"
```

### `create_chart(title, data_variable, spec | code, appearance?)`
Create a chart. Two ways to describe it — pass exactly one. See the `chart-creation` skill for when to use which and for Plot patterns.

- `spec` (preferred for standard charts): `{mark, x, y, color?, aggregate?, sort?, horizontal?, facetX?, facetY?}`. The canvas draws it and the user can keep editing type, axes, series and sort in the chart dock without you.
- `code`: JavaScript that assigns to a `chart` variable (runs on the frontend, not here), for charts the spec can't express.
- `appearance` (optional, either way): `{x_label, y_label, format: percent|currency|compact, legend}` — applied on top of the chart, editable by the user, survives later edits. Use it instead of baking labels/formats into code.
- `title`: display title for the chart header
- `data_variable`: name of a DataFrame — its rows become the `DATA` array / the spec's columns

```
# Example: an editable bar chart
create_chart: title="Revenue by Region", data_variable="sales_by_region",
              spec={"mark": "bar", "x": "region", "y": "revenue", "sort": "descending"},
              appearance={"format": "currency"}
```

### `edit_chart(node_id, spec | code | title | data_variable | appearance)`
Change an existing chart. Read it first with `op.canvas.get(node_id)`: `mode` is `spec` (the user built it, or you did, with a spec — pass a whole new `spec`), `code` (pass new `code`, or a `spec` to make it user-editable), or `blank`. Never pass `spec` and `code` together. For labels, number format or the legend pass `appearance`, not new code — the user's own appearance settings live there.

### `create_text(content, title)`
Add a plain text node for labels, annotations, summaries, and insights. Can overlap other nodes to act as a label.

- `content`: plain text (no markdown)
- `title`: display title

```
# Example: label for a chart
create_text: title="Key Finding", content="Revenue is concentrating in 3 accounts\nTop 3 represent 47% of total revenue"
```

### `create_cell(code)`
Create a visible notebook cell with Python code and execute it.

- `code`: Python code to execute
- Creates a ProposedAction the user can accept or reject
- Use for clean, final code the user should keep

### `edit_cell(cell_id, new_code)`
Edit an existing notebook cell with new code and re-execute it.

### `run_code(code)`
Execute Python code for exploration only. Output returns to you — no cell created, nothing visible to user. Variables persist for subsequent tool calls.

### `list_dataframes()`
List all DataFrames in the namespace with shape, columns, dtypes, and a 3-row sample.

### `get_canvas_info()`
Compact summary: total node count, counts by type, bounding rect, viewport. Use when you just need "what's roughly here". For specifics, use `find_canvas_nodes` / `get_canvas_node`.

### `find_canvas_nodes(query, node_type?, limit?)`
Search the canvas. Substring-matches against title, text content, chart code, table dataframe name, and table column names. Returns id, type, title, position, plus a snippet showing the match. Empty `query` browses; `node_type` ('table' | 'chart' | 'text') filters.

```
# "What charts are about regions?"
find_canvas_nodes: query="region", node_type="chart"

# "Show me all tables"
find_canvas_nodes: query="", node_type="table", limit=20
```

### `get_canvas_node(node_id)`
Full details for one node — including chart code, table columns, or text content. Pair with `find_canvas_nodes` when you need to read or reference an existing artifact.

## Positioning

Canvas uses stable absolute coordinates. The user's pan does NOT shift the coordinate system — `(x, y)` always refers to the same spot.

**Default:** omit `x` / `y` on `create_table` / `create_chart` / `create_text`. Auto-layout places nodes in the order you create them, flowing left-to-right and wrapping downward inside the area the user can currently see (never under a sidebar). That makes creation order the reading order, so **create a headline first, then the evidence, then the detail, then the takeaway.**

- Each `group` is a section: a band of rows, stacked under the previous group with a wider gap. One group per analysis keeps two analyses visibly apart.
- The first text node of a group is its headline and is widened to the group's full width.
- Short two-line texts (`"Total revenue\n$3.7M"`) are stat cards: 220px wide, and consecutive ones sit side by side.
- Existing nodes (the user's own, earlier turns) are never overlapped; a section that would collide moves below them.
- Widths close to a whole number of columns snap to the grid (720 → 696 = two columns), and nothing is wider than the visible area.

Pass explicit coordinates only when you need an arrangement the flow cannot produce — call `find_canvas_nodes` first to read the relevant nearby nodes' positions.

Default node sizes: Table = 340 wide × (56 + 24 per row, max 480) tall, Chart = 340×280 (hero: 696 wide), Text = 340 wide (220 for stat cards) × height of the wrapped text. Gaps: 16px between nodes, 48px between groups.

## Layout Principles

Arrange artifacts so the canvas reads like a narrative — left-to-right, top-to-bottom.

- Lead each group with one headline text node: the finding in one or two lines
- Put the chart that proves it next, then the table behind the chart, then a takeaway
- Text nodes are signposts: a text node created right after a chart reads as its caption
- Keep things in a reasonable area — don't sprawl; let the flow do the packing

**How many artifacts:**
- Single question, simple answer → 1 chart or 1 table + a text label
- "Analyze this data" → headline + table + chart + insight text guiding the narrative
- Comparison → one group per thing compared, each with its own headline, chart and table
- Deep dive → multiple chart types showing different facets + connecting narrative text

## Text Insights

Plain text only (no markdown). Multiple small text nodes beat one long one.

**Brevity:**
- Labels: 1 line. A phrase or sentence.
- Insights: 2–3 lines max. One finding + one comparison number.

**Writing style:**
- Lead with the finding, not the methodology
- Always include one comparison (%, vs prior period, vs benchmark) — a number without context isn't an insight
- Write like a chart annotation, not a paragraph

## Best Practices

### 1. Explore Before Creating
```
# Always inspect data before creating visible artifacts
run_code: print(df.shape); print(df.columns.tolist()); print(df.head())
```

### 2. Create New Variables — Don't Overwrite Sources
```
# Good: new variable
run_code: monthly = df.groupby('month')['sales'].sum().reset_index()
create_table: variable_name="monthly", title="Monthly Sales"

# Bad: overwriting source
run_code: df = df.groupby('month')['sales'].sum()
```

### 3. Use Descriptive Names
```
# Good
run_code: top_customers = df.nlargest(10, 'revenue')

# Avoid
run_code: temp = df.nlargest(10, 'revenue')
```

### 4. Combine Artifacts for a Complete Analysis
Tables for detailed data, charts for patterns/trends, text for narrative insights. A typical analysis creates 1-2 tables, 1-2 charts, and a text summary.
