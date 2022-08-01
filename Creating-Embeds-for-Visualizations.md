This feature was suggested in Budgets for Justice. After testing with iFrames here: https://codepen.io/PixeledCode/pen/bGLXqgz, I think it is possible with less effort. 

In the case of Next.js, we can create a new page where we will only show the component required for iFrame. In this case, it’s the visualization component. We will need to read the URL and, based on that fetch datasets, exactly how we are doing on the Explorer page.

Note that this approach isn’t exactly scalable as we might have to create different pages for different components that need to be embedded. 
React fixes this as we can use the URL to route to the component. In Next.js, URL only leads to pages.

**CSS Ideas:**
* Use CSS variables to pass props to styled-components for dynamic styles. Eg: style={{ '--color': color, ...style, }}
