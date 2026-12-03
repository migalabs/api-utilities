---
name: charts-in-terminal
description: Render numeric data as charts with `npx chartli` — terminal ASCII, braille, unicode, sparklines, bars, columns and heatmaps, or a high-resolution SVG file. Use this skill whenever the user asks to plot, chart, graph, visualize or compare numbers, especially after fetching a numeric dataset from an MCP data tool. Covers chart selection, CLI flags, stdin input format and SVG export.
---

# Charting Numeric Data with `npx chartli`

Use this skill whenever numeric data needs a visual: a time series, a quick comparison,
or a chart to keep and share. It works on plain whitespace-separated numbers, so it is
independent of where the data came from.

If the numbers come from the MigaLabs Ethereum API, consult `ethereum-quickstart` for
units and identifier conventions before plotting.

## Where to run it

- Run `npx chartli` on the client side, never on a remote MCP server process.
- If the user is not in a coding agent's terminal, or wants something better looking
  than terminal text, use `-t svg` and hand them a file they can open in a browser or
  image viewer. See "SVG mode" below.

## Supported chart types (`-t` / `--type`)

- `ascii` (default): classic ASCII line chart — best general-purpose time series.
- `spark`: compact inline sparkline — best for a quick trend across many points.
- `bars`: horizontal bars — best for comparing a handful of categories.
- `columns`: vertical columns — best for a handful of categories; see the special input
  rule below.
- `unicode`: Unicode block bars/columns.
- `braille`: high-density Braille plot — needs fewer points or more height to read well.
- `heatmap`: 2D grid/matrix (e.g. session vs. day, or a metric matrix).
- `svg`: vector chart written to a file — highest resolution, works outside the terminal.

## Key flags

- `-t <type>` / `--type <type>`: chart mode (above).
- `-w <n>` / `--width <n>`: width in columns (terminal) or pixels (svg).
- `-h <n>` / `--height <n>`: height in rows (terminal) or pixels (svg).
- `-m <mode>` / `--mode <mode>`: `circles` (default) or `lines` — **svg only**.
- `--first-column-x`: treat the first numeric column as x-axis values/labels.
- `--x-labels <list>`: comma-separated explicit x-axis ticks or row labels.
- `--series-labels <list>`: comma-separated series/category names.
- `--x-axis-label <text>` / `--y-axis-label <text>`: axis titles.
- `--data-labels`: print raw values near plotted points/bars where supported.

## Input format

Whitespace-separated numeric rows, with an optional header row. A header is detected when
the first line contains any non-numeric cell.

```text
day sales costs profit
1 10 8 2
2 14 9 5
3 12 11 3
```

With `--first-column-x`, the first numeric column becomes the x-axis labels; the first
header cell becomes the x-axis title and the remaining headers become series labels. For
ordinary two-column data, the second header cell becomes the y-axis title.

For time series, order rows oldest → newest so the chart reads left to right. Use a
sequential index as the first column when `--first-column-x` is set, and keep long
identifiers (hashes, large IDs, raw timestamps) out of the x column — they collide and
make the axis unreadable.

## Rules

1. **Make units comparable before charting.** Normalize values to a common, human-scale
   unit first, and never mix scales or units in one series.
2. **Pipe numbers via stdin on the client.** Pass whitespace/tabular or CSV-like numeric
   rows into `npx chartli` on stdin; never shell out from the MCP server process.
3. **Keep terminal output readable.** Default to `-w 60` and `-h 12` to `16`. Output width
   is roughly `categories × max(label length) + gaps`: 50 items labelled `b1`…`b50` is
   about 200 columns, so split into panels of ≤25 or use short `--series-labels`.
   For the x-axis, use a short sequential index (`1..N`) and put the real range in
   `--x-axis-label`.
4. **Match the chart type to the data.** Use `spark` or `ascii` for time series; `bars` or
   `columns` for a few categories; `heatmap` for matrices; `svg` for anything that should
   look good outside a terminal.
5. **Prefer derived, comparable metrics when available.** Rates, ratios, percentages and
   per-unit values are usually more informative than raw totals when the underlying
   scale varies.

## Chart-type recipes

### ASCII line (two-column time series)

```bash
printf "day value\n1 3120\n2 3185\n3 3150\n4 3240\n5 3295\n" | \
  npx -y chartli -t ascii -w 48 -h 12 --first-column-x --data-labels
```

### Long time series (readable x-axis)

For many points, use a `1..N` index as the first column and put the real range in
`--x-axis-label`. Long labels as `--x-labels` crowd the axis and are hard to scan.

```bash
printf "idx value\n1 36.5\n2 44.0\n3 44.5\n" | \
  npx -y chartli -t ascii -w 60 -h 14 --first-column-x \
  --x-axis-label "index (1 = first item)" --data-labels
```

### Sparkline (many points, quick trend)

```bash
awk '{print $2}' values.txt | npx -y chartli -t spark
```

### Horizontal bars (few categories)

```bash
printf "metric value\nvisits 176\ntrials 29\npaid 10\n" | \
  npx -y chartli -t bars -w 28 --first-column-x --data-labels
```

### Columns (few categories) — special input rule

`columns` renders **only the last data row**, normalized per column. A plain 50-row time
series piped into `columns` produces blank bars. To get correctly scaled bars, give each
category its own column and supply at least two rows: a min row (e.g. `0`) and a max row
(e.g. the global maximum), then put the real values in the **last** row. All columns must
share the same min/max so the heights are comparable.

```bash
{
  printf 'a b c d e\n'
  printf '50000000 50000000 50000000 50000000 50000000\n'   # shared max
  printf '0 0 0 0 0\n'                                     # shared min
  printf '28524295 16019418 58404538 12330668 30939686\n'  # last row = plotted values
} | npx -y chartli -t columns -h 12 --y-axis-label "Value"
```

If you need to show 20–50 points as columns, emit one column per point, split into panels
of ≤25 to avoid over-wide output.

### Braille

```bash
printf "1 3120\n2 3185\n3 3150\n4 3240\n5 3295\n" | \
  npx -y chartli -t braille -w 16 -h 8
```

Braille at `-w 60 -h 14` with 50 points can be nearly invisible; prefer `spark` or
`ascii` for long time series, or increase `-h`.

### Heatmap

```bash
printf "day sales costs profit\n1 10 8 2\n2 14 9 5\n3 12 11 3\n" | \
  npx -y chartli -t heatmap
```

### SVG mode (outside the terminal / higher resolution)

Use this when the user is not in a coding agent's terminal, wants a chart to keep, share,
or embed, or simply wants better resolution than text. `-w`/`-h` are pixel dimensions, so
larger values produce higher-resolution output. Use `-m lines` for time series or
`-m circles` for scattered points. `chartli` prints a banner before the XML, so strip
everything before `<?xml`.

```bash
printf "day value\n1 10\n2 20\n3 15\n" | \
  npx -y chartli -t svg -m lines -w 640 -h 240 --first-column-x --data-labels \
  | sed -n '/^<?xml/,$p' > /tmp/chart.svg
```

Then tell the user the file path so they can open it in a browser or image viewer. If the
session supports file artifacts, attach the `.svg` file.

## Edge cases / gotchas

- `--first-column-x` requires at least two numeric columns.
- If the first line is all numeric, there is no header and generic `S1`, `S2`… labels are used.
- `columns` with only one data row renders blank (zero delta, nothing to normalize).
- `columns` cycles glyphs (`█ ▓ ▒ ░ ■ □`) across columns; for a single series this looks
  striped — use `ascii`/`spark` if that is distracting.
- Long x ranges (1–50) crowd together on the ascii x-axis. `--x-labels` is **not** a
  thinning mechanism: it needs one entry per data point, and blank or short lists are
  silently padded with the default `1..N` indices. To keep the axis legible, use a `1..N`
  index column with no `--x-labels` and put the real range in `--x-axis-label`; for sparse
  real tick labels, split into panels of ≤25 points or use `-t svg`, where there is more
  horizontal room.
- Use `npx -y chartli` in non-interactive agent sessions to avoid an install prompt.
