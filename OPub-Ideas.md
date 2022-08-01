## Creating Embeds for Visualizations

This feature was suggested in Budgets for Justice. After testing with iFrames here: https://codepen.io/PixeledCode/pen/bGLXqgz, I think it is possible with less effort. 

In the case of Next.js, we can create a new page where we will only show the component required for iFrame. In this case, it’s the visualization component. We will need to read the URL and, based on that fetch datasets, exactly how we are doing on the Explorer page.

Note that this approach isn’t exactly scalable as we might have to create different pages for different components that need to be embedded. 
React fixes this as we can use the URL to route to the component. In Next.js, URL only leads to pages.

**CSS Ideas:**
* Use CSS variables to pass props to styled-components for dynamic styles. Eg: style={{ '--color': color, ...style, }}

***

## Downloading Visualizations

Two ways to approach this issue, both require using a custom backend:
1. On every download click, spin up a virtual browser in the backend, render the visualization, and download it. We can store the downloadable files in the database using the page URL as a key for future downloads.
2. This approach is similar to the previous one. Still, instead of waiting for the user to click on the download button to generate the viz (in case it has not been developed previously), we pre-generate it. We can create a webhook that checks whenever a new dataset is created/uploaded and then creates the downloadable files.

Notes:
1. I think option 1 is more scalable than 2.
2. We must consider what happens when a dataset is modified. One way is to create a hash using the dataset file name, which should change every time the dataset is updated.
3. It’s also better to use SVGRenderer for ECharts than Canvas because it’s easier to create a canvas from SVG than another way around.

***

## Researching into UI Libraries

Developing each component that is accessible and has cross-browser support takes weeks, and for more complex ones, even months if we want to do testing.

UI libraries restrict styling and functionalities, which we can resolve by using Headless UI Components. They work by providing us with APIs and functionality without imposing their styles. Some of them also give flexibility with functionality.

[We can read more about them here](https://medium.com/@nirbenyair/headless-components-in-react-and-why-i-stopped-using-ui-libraries-a8208197c268).

One such library is react-table, which we already use in OPub and Constituency Dashboard. Another is the keen-slider, which works on the same principle, but for carousals.

After research, these are the two headless UI libraries that I suggest:

* [Reach UI](https://reach.tech/)
* [Radix UI](https://www.radix-ui.com/) **(selected)**

Also, look at https://stitches.dev/ for the styling of these components.

Using them would increase the development speed of components and keep them accessible while not restricting styles and functionality.
