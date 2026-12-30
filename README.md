# PlanCount

[Open the live application](https://hannahmohd.github.io/PlanCount/)

PlanCount reads electrical and lighting drawings, measures visible wire paths and creates a reviewable bill of materials. The browser edition requires no account or local installation.

## Evaluation walkthrough

1. Open the demo. The two fictional office plans were analyzed in advance. Revision B has 20 accepted lights and one blurred fixture awaiting review.
2. Select **Changes** to inspect the additions, removal, extended wire and review change. Select **Bill of materials** to return.
3. Inspect the orange mark. Choose **Accept & save** to bring the light count to 21, then check **Review log**. Use **Export** for CSVs or a full SQLite database.
4. For fresh analysis, use **Import drawing** with [A](E-101-A.pdf) followed by [B](E-101-B.pdf). Use the same new drawing ID, revisions A then B, 40 m full width and blue wires. The first analysis downloads the browser runtime and may take a minute. Keep the page open while processing.

## How it works

The page runs Python, SQLite, NumPy and OpenCV in a Pyodide worker. PDF.js reads PDF pages and embedded labels. Tesseract.js and a basic block-character reader help with raster tags. Libraries are fetched from jsDelivr. New drawings and corrections are processed on the visitor's device. SQLite snapshots are stored in IndexedDB in that browser profile. Clearing browser data removes saved work. Export before switching devices or using a shared computer. Use only drawings approved for this environment.

PlanCount detects circled crosses and circled S symbols. It also proposes colored circular crosshairs as lights and horizontal or vertical stroked S symbols as switches. These additional candidates need review before inclusion in the BOM. Small symbols, legends and overlapping annotations can lead to misses or extra matches. For unfamiliar symbols, select a sample with the drawing tools. Check the scale before using distances. Without calibration, wire measurements use pixels. Revisions must share the same orientation and framing.

Results are estimates. Complex routes, repeated labels, walls, legends and poor scans can cause mistakes. Confirm measurements against the original before procurement. This prototype has been tested on fictional sheets only.

## Files

- **index.html** contains the interface, demo snapshots and browser import code.
- **engine.js** contains the Python analysis and database logic and its worker adapter.
- **office.bin** is a clean SQLite seed generated from the two fictional plans.
- [PlanCount.zip](PlanCount.zip) includes the desktop Python source, browser build source, examples and integration tests. Extract the archive, install the desktop dependencies as described in its README and run python build_web.py to regenerate the web build.

To run the published files locally, serve the repository root with python -m http.server 8000 and visit http://localhost:8000 in a recent desktop browser.

## Automatic routing

Use **Import drawing** and leave wire strokes on **Auto**. PlanCount checks colored lines and chains of short dashes, then tries dark strokes if it finds no colored routes. Use **Dark lines** to inspect monochrome layers explicitly. Inspect the highlighted routes under Items. Dashed connections can represent switching relationships. Only accept a route as cable when the drawing supports that interpretation. Path lengths follow the traced bends. Enter a known sheet width for scaled measurements.

PDF text and OCR can supply circuit references such as CKT #17, LP-1/12 and DB-A-06. Verify panel references and ambiguous labels against the schedule. Without readable IDs, the program cannot establish the number of electrical circuits from switching arcs alone. Reimport older scans under a new revision to use this detector.
