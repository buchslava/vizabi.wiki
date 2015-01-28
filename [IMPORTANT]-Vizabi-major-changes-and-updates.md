## How to read/write this:

Write the date, the title of the change linked to the merge commit, and description on what has changed and how developers should adapt their code to the latest changes. **Only do it for major updates that affect what other people's work and only when they're merged to `develop`**

Example:
##14 Jan 2015 - [Interpolation introduced](https://github.com/Gapminder/vizabi/commit/3b42ea226c22e6b21fb7d6a4e5ae07e09d9d3bdc)

Description  
Real-time interpolator has been added to model.js getValue().  
No prefill solution has been added yet (that will do for now and we'll see if we need more)

What you have to change  
Interpolation requires the animatable variable (in our cases time) to be interpolatable. So whenever there is "time" in the dataset, it should be a Date object. No time as strings '1997' anymore. Your tools might need a minor adjustment, like removing Date to string conversion:  
replace this     
`d3.time.format(this.model.time.formatInput)(this.model.time.value);`  
to just this  
`this.model.time.value;`

update: for example, see how i updated a mountain chart tool (mountain.js) to support interpolation [here]
(https://github.com/Gapminder/vizabi/commit/052ef23c8f9cde548486e8205b8df183f1963b27). 
The change is just 2 lines of code