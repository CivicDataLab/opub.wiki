Two ways to approach this issue, both require using a custom backend:
1. On every download click, spin up a virtual browser in the backend, render the visualization, and download it. We can store the downloadable files in the database using the page URL as a key for future downloads.
2. This approach is similar to the previous one. Still, instead of waiting for the user to click on the download button to generate the viz (in case it has not been developed previously), we pre-generate it. We can create a webhook that checks whenever a new dataset is created/uploaded and then creates the downloadable files.

Notes:
1. I think option 1 is more scalable than 2.
2. We will have to think about what happens when a dataset is modified. One way is to create a hash using the dataset file name, which should change every time the dataset is updated.
3. It’s also better to use SVGRenderer for ECharts than Canvas because it’s easier to create a canvas from SVG than another way around.
