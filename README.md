# ocr_2: raw OCR text

Machine-read text (Chandra 2) of the *Sessional Papers of the Dominion of Canada*, 1867–1900 (Canadiana series `oocihm.9_08052`), and of the *Tables of the Trade and Navigation* of Canada and the Province of Canada (Statistics Canada catalogue CS4-4), from publications.gc.ca.

423 volumes, 357,586 scan pages. This is raw OCR, uncorrected, as the model produced it. It is a data
repository: research projects cite and display passages from these files (see *Citing a passage*), and
[ocr_1](https://github.com/jburnford/ocr_1) holds the sources of Global Ghost Acres.

## Layout

| Path | What |
|---|---|
| `manifest/volumes.tsv` | One row per volume: identifier, title, date, the scan it was read from (`source_url`), pages, OCR settings and dates, licence, and the path of its text |
| `manifest/pieces.tsv` | Volumes read in pieces: each piece and the scan page it starts on |
| `text/<volume_id>/<volume_id>.md` | The whole volume as one Markdown file. Tables are HTML `<table>` elements |
| `text/<volume_id>/<volume_id>_metadata.json` | Chandra's page metadata (page size, token counts), `page_num` = scan page |
| `scripts/build_ocr_release.py` | Builds this tree from the OCR output folders |

**Page markers.** Where a volume has them, a line of the form `12------…` opens scan page 12 (pages count from 0, in
the order of the PDF; page 0 has no marker). Printed page numbers appear in the running heads where the OCR kept them.

## Citing a passage

Cite the printed work by volume and page as usual, and point to the OCR text at a fixed commit, so that line numbers
never move:

    https://raw.githubusercontent.com/jburnford/ocr_2/<commit>/text/<volume_id>/<volume_id>.md

with the scan page (from the page marker) and the line range. A research site can fetch that file and show the
passage with line anchors. The files are not edited in place: corrections, if any, come as new commits.

## Sources

Canadiana (canadiana.ca) for the Sessional Papers; publications.gc.ca (Government of Canada Publications) for the Trade and Navigation tables. `source_url` in the manifest links each scan.

## Notes

Two OCR runs are mixed. 308 Sessional Papers volumes come from the second run (headers and footers kept, page markers). The other 63 come from the first run, with Chandra's defaults: running heads and folios dropped, no page markers, so their text can be cited by line but not by scan page. The 52 Trade and Navigation volumes also have no page markers. `ocr_config` says which is which. Volume `oocihm.9_08052_13_7` was never OCR'd.

## OCR

Chandra 2 (`datalab-to/chandra-ocr-2`) served by vLLM on Alliance Canada and university GPU clusters. Settings and
dates per volume are in `ocr_config` and `ocr_dates`. Known limits of the model: rows of large tables can slip;
image descriptions written by the model appear as image alt text (the images are not included); blank pages may be
empty or, rarely, filled with invented text.

## Licences

- **CC0 1.0** (423 volumes): the OCR text is dedicated to the public domain under [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/). The printed works are out of copyright and were read from open scans.

Each volume's licence is in `manifest/volumes.tsv`, column `licence`.

## Contact

Jim Clifford, HGIS Lab, University of Saskatchewan.
