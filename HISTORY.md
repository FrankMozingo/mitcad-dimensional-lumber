# Dimensional Lumber Library — History

## Current context
US lumber and sheet library v1.2.0: 18 lumber sections, eight sheet thickness/material options, labeled previews for every row. Sheets default to 48 x 96 inches with editable W/H. Native sources under lumber/ and sheets/. Nominal sheet thicknesses require checking against purchased stock; density unspecified.

## 2026-12-01
Created requested shareable library. All 18 sections recomputed with installed MitCAD CLI; every feature OK and all bounding dimensions checked. Library check passes; warnings: no tile preview and mount frames absent from manifest metadata (native design contains six working frames). ZIP includes use instructions and upstream license. Local Git library fetched into installed cache; desktop insertion not exercised.

## 2026-12-01 — GitHub publication
Frank approved public publication. Created https://github.com/FrankMozingo/mitcad-dimensional-lumber, pushed main and v1.0.0. Added URL installation instructions. Verified PUBLIC visibility and successful MitCAD built-in HTTPS fetch without Git. Desktop insertion remains untested.


## 2026-12-01 — Timber picker support
Added BUILD profile/timber metadata, actual and nominal sections for all 18 configurations, six frame declarations, and editable length plus imperial stock lengths. Released v1.1.0. Verified library validation, Timber candidate discovery and BUILD placement of a 1000 mm 2x4 with timber classification and correct 88.9 x 38.1 x 1000 mm bounds. Density stays unspecified; cut-list mass unavailable. Desktop UI not exercised.


## 2026-12-02 — Sheet goods and labeled previews
Frank requested MDF and plywood in 3/4, 1/2 and 1/8 inch, hardboard in 1/4 and 1/8 inch, and nonblank size previews for the library. Added three native parametric sheet designs with eight configurations, BUILD panel metadata and 4x8-foot stock. Added 26 labeled PNG previews with per-row mappings, retaining the existing lumber ID. MitCAD 0.79.0 library validation passes (only existing unspecified lumber density warning). Inserted all eight configurations through installed CLI with W=600 and H=1200 mm; checked one solid and exact width, length and thickness for each. Desktop picker appearance not exercised.

Published v1.2.0 to the existing GitHub library and fetched it successfully into MitCAD's installed library cache. Verified the 2X4 preview is readable. Working tree clean after publication.

