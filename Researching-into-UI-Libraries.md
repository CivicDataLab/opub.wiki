Developing each component that is accessible and has cross-browser support takes weeks, and for more complex ones, even months if we want to do testing.

UI libraries restrict styling and functionalities, which we can resolve by using Headless UI Components. They work by providing us with APIs and functionality without imposing their styles. Some of them also give flexibility with functionality.

[We can read more about them here](https://medium.com/@nirbenyair/headless-components-in-react-and-why-i-stopped-using-ui-libraries-a8208197c268).

One such library is react-table, which we already use in OPub and Constituency Dashboard. Another is the keen-slider, which works on the same principle, but for carousals.

After research, these are the two headless UI libraries that I suggest:

* [Reach UI](https://reach.tech/)
* [Radix UI](https://www.radix-ui.com/) **(selected)**

Also, look at https://stitches.dev/ for the styling of these components.

Using them would increase the development speed of components and keep them accessible while not restricting styles and functionality.