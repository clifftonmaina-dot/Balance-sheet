# Balance Sheet

A static HTML and CSS balance sheet for **AcmeWidgetCorp** comparing **Assets**, **Liabilities**, and **Net Worth** across 2019, 2020, and 2021.

## What Is Happening in This Project
- **`index.html`**: Structures three financial tables (*Assets*, *Liabilities*, and *Net Worth*) inside a centered `<section>` container, with a visual sticky year header (`#years`) paired with screen-reader-only year headers (`.sr-only`) inside each table.
- **`styles.css`**: Styles table layout, sticky positioning, double-bottom borders (`4px double`) on total rows, hover highlights on totals, and row-level background striping with `linear-gradient`.

## What I'm Practicing
- Semantic HTML table structure (`<caption>`, `<thead>`, `<tbody>`, `<th>`, `<td>`) and accessible hiding (`.sr-only` with `clip` and `clip-path`)
- CSS Flexbox layout (`flex-direction: column-reverse` on `h1 .flex`) and `position: sticky` (`#years`)
- Attribute and pseudo-class selectors (`tr[class="total"]`, `tr.data td:last-of-type`, `span:first-of-type`, `tr.total:hover`)
- Mixing layout units (`rem`, `%`, `px`, `calc(100% - 12rem)`) and `box-sizing: border-box`

## What I Learned
- Pairing `aria-hidden="true"` on a visual header bar (`#years`) with `.sr-only` headers inside each table keeps visual layout clean while preserving table context for screen readers.
- `flex-direction: column-reverse` on `.flex` lets you flip visual order in CSS without reordering the HTML elements.
- A two-stop `linear-gradient` (`#dfdfe2` up to `1.845rem`, then `white`) creates a clean horizontal band effect behind table rows, and `4px double` gives classic accounting total underlines.
- A few details worth double-checking on next pass: `Credit` under *Liabilities* has `class="current"` on `$75` while `Loans` and `Expenses` have `class="current"` on their `2021` cells, and `tr.data th .description` uses `margin-right: -13.5rem`—good to test on narrow viewports to watch for horizontal overflow.

## Next Steps
- Test responsiveness at mobile widths and check whether `.description` negative margin causes horizontal scroll.
- Add this `README.md` and set the repository **About** description and topics.
