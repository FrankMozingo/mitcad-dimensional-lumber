# US Dimensional Lumber for MitCAD

18 nominal sections: 1x2/3/4/6/8/10/12, 2x2/3/4/6/8/10/12, 4x4/6/8, 6x6. Geometry uses typical US dry dressed dimensions (2x4 = 1.5 x 3.5 inches). Square edges, no eased radius. Verify purchased stock for fitted work. No species, grade or structural rating is assigned.

## Install from GitHub

In MitCAD, open Libraries, add https://github.com/FrankMozingo/mitcad-dimensional-lumber and Fetch. Then Insert from Library, choose US Dimensional Lumber, select a nominal size, and set L. Fetch updates from the same URL.

Version 1.1.0 also appears in BUILD > Timber. Click the Component tile, search US Dimensional Lumber, select a nominal size, then use the Timber window for length, direction, lie and placement. After updating the library, reopen the Timber picker. Stock lengths are 6, 8, 10, 12, 14, 16 and 20 feet; custom cut lengths remain editable. Species and density are unspecified, so cut-list mass is not calculated.

## Use and share
Extract the ZIP to a permanent folder. Open lumber/us-dimensional-lumber.mitcad directly, choose a configuration and edit L (default 96 inches / 2438.4 mm). Length accepts unit expressions such as 8 ft or 92.625 in. The section is centered on XY and length runs along +Z. Six mount frames support assembly placement.

For the library browser, the extracted folder must be a Git repository: run `git init`, `git add .`, and `git commit -m "Initial lumber library"` in it. Enable Libraries > Use the installed git program, then add that folder path and Fetch. Insert from Library, select US Dimensional Lumber and a size, and set L. Alternatively host that repository on a Git service and share its URL.

The ZIP is the portable package; no external textures or model links are needed. MIT licensed, including the adapted Mitcad contributors timber sketch, mounts and embedded textures. Source: https://github.com/mitcad/parts (sawn-timber/timber-sawn.mitcad).


