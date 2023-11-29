# Class - Refactoring
<img src="https://github.com/Juul03/ID-tech-track-23-24/assets/118166691/9c5253f4-b2f6-4c2e-8dcb-92191cde8a18" width="35%" alt=""/>

## Refactoring
**Step 1 - Removing dead code** 

This step includes deleting:
* Code in comments
* Unused code
* Console.logs

example:
This code was used to count the amount each gender occures in a type of incident, later on, I changed it to counting the amount each incident description appeared. Even later I found another way to do it better, so this code could be deleted
```js
			// let genderCounts = {};

			// const countGenderOccurrence = (specificIncidentData) => {
			// 	genderCounts = {};
			// 	specificIncidentData.forEach((incident) => {
			// 		const description = incident.description;
			// 		genderCounts[description] = (genderCounts[description] || 0) + 1;
			// 	});
			// 	return genderCounts;
			// };

			// countGenderOccurrence(specificIncidentData);

			// console.log('Data on clicked', genderCounts);
```

Also I added TODO's with the todo tree extension from visual studio code. Those comments are deleted in this fase as well

```js
// TODO: change the svg width and hjeight based on the sqaure root of the incidents leafes
```

**Step 2 - change unsuitable function names**

Some function names needed to be updated because they did not represent their initial behavior anymore.

example:
```js
// OLD NAME
	// Function to log formData whenever it changes
	const logFormDataOnChange = () => {
		// Subscribe to changes in the formData store
		formData.subscribe((value) => {
			const newAge = parseInt(value.age);
			if (!isNaN(newAge)) {
				const newInterval = [newAge - 5, newAge + 5];

				// Update the values of the slider
				if (slider) {
					slider.set(newInterval); // Set the new values for the slider
					ageInterval = newInterval; // Update the ageInterval variable
				}
			}

			updateChart();
		});
	};

// NEW NAME
	// Function to adjust the slider interval whenever the formdata input changes
	const logFormDataOnChange = () => {
		// Subscribe to changes in the formData store
		formData.subscribe((value) => {
			const newAge = parseInt(value.age);
			if (!isNaN(newAge)) {
				const newInterval = [newAge - 5, newAge + 5];

				// Update the values of the slider
				if (slider) {
					slider.set(newInterval); // Set the new values for the slider
					ageInterval = newInterval; // Update the ageInterval variable
				}
			}

			updateChart();
		});
	};
```

**step 3 - Combine same functions**

Sometimes it can happen that 2 functions are written which are actually doing the same. I have 2 functions that are exactly the same. Those functions both count the incidentTypeOccurence, but both save them in a different const. They both return that const, so basically I do not even have to change a lot in my code, only removing one of the 2 functions, and replacing all the countFilteredIncidentTypeOccurrences(data) to the first functions name

example
```js
	// Count the amount of times 1 incident occures
	const countIncidentTypeOccurrences = (incidents) => {
		const incidentTypeCounts = {};

		incidents.forEach((incident) => {
			const incidentTypes = incident.description_short;
			incidentTypeCounts[incidentTypes] = (incidentTypeCounts[incidentTypes] || 0) + 1;
		});
		return incidentTypeCounts;
	};

	// Function to count incident type occurrences in filtered data
	// REMOVE THIS FUNCTION
	const countFilteredIncidentTypeOccurrences = (filteredData) => {
		const typeCounts = {};

		filteredData.forEach((incident) => {
			const incidentType = incident.description_short;
			typeCounts[incidentType] = (typeCounts[incidentType] || 0) + 1;
		});
		return typeCounts;
	};

	const updateChart = () => {
		filteredIncidentData = filterDataByAgeInterval();
		// Remove the following line and...
		// filteredIncidentDataOccurences = countFilteredIncidentTypeOccurrences(filteredIncidentData);
		// ...replace it for the second
		filteredIncidentDataOccurences = countIncidentTypeOccurrences(filteredIncidentData);
		createChart(filteredIncidentData);
	};

```

After removing this function, I found out that I even did not use the filteredIncidentDataOccurences. I only had a let that declares the value, but it is never used in the rest of the code. So I deleted it.

# Deployment
## Fixed npm run build issue
The data could not fetch when I used npm run build, this was the case because the data file was placed in the src directory instead of the static directory. when I changed that, and also the path to fetch the data, everything worked completely fine in the preview

## Vercel
I used vercel as my deployment environment. I connected my Github account and deployed the "my-app" directory on there.

I did not get any errors when I runned my npm run build and loaded the preview. Vercel did have an error.. Luckily the terminal in Vercel is pretty clear at sharing the bugs and it showed that it could not find the treemap:

``` terminal
Could not resolve "../components/Treemap.svelte" from "src/routes/+page.svelte"
```
At first, I did not understand the error, after a closer look, I discovered that the Treemap should not be written with a capitalized letter, so I changed that on my main branch and tried the Vercel deployment again.

```js
// Initial code
import Treemap from '../components/Treemap.svelte';

// Changed code
import Treemap from '../components/treemap.svelte';
```

### Styling
The deployment was succesfull now, but the styling was not added unfortunately. I had a scss processor in my config file and I added the paths of the directories that includes scss. After running the build again in Vercel, some styling appeared on the components, but it was still very blank:

```js 
const svelteConfig = {
	preprocess: preprocess({
		scss: {
      includePaths: [
        'src/components',
        'static',
        'node_modules'
      ],
	  	}
	})
};
```

I have tried a couple of things to get the scss generalstyling to be used in the build application: 
* Adding @import statements in each component of the generalstyling (Did not work and is incorrect, because not all styling of the generalstyling is used in each component)
* Adding @import statement on the page.html (Did not work)
* Changing the path to the scss stylesheet a hunderd times. With '.', without '.', with '../../' etc. (Did not work)

After trying for a day, I gave up. The next day, I tried again with a fresh start. I took a look back at the previous application I build with scss, and that one used a scss compile in the scripts of package.json. This script converts the scss file to css with the following line:

```js
"scripts": {
		"compile": "sass --watch --no-source-map static/generalstyle.scss static/generalstyle.css"
	},
```
to run the code, use the following command in the terminal:

```bash
npm run compile
```

Now the scss file is compiled to a css file everytime the scss file is saved with new changes. After compiling, I changed the link to the stylesheet in the head from generalstyles.scss to the compiled generalstyle.css and let Vercel build the application again. Now the styling works!


# Tooltip issue fixed
I wanted to add a tooltip on my treemap, that when users hover over a specific incident, the tooltip shows the full description that belongs to that incident. Unfortunately, the tooltip did not work at first, and I did not know why:

```js
// Append rectangles to the enter selection
				enterSelection
					.append('rect')
					.attr('fill', (d) => (d.data.gender === 'f' ? 'pink' : 'lightblue'))
					.attr('stroke', 'var(--primary-color)')
					.attr('x', (d) => parentLeafX0 + d.x0)
					.attr('y', (d) => parentLeafY0 + d.y0)
					.attr('width', 5)
					.attr('height', 5)
					.transition()
					.duration(2000)
					.ease(d3.easeBackInOut)
					.attr('width', (d) => d.x1 - d.x0)
					.attr('height', (d) => d.y1 - d.y0)
					.attr('rx', '5px')
					.attr('ry', '5px')
					.style('stroke', 'transparent');
					.on('mouseover', (event, d) => {
						const tooltip = document.querySelector('.tooltip');
						tooltip.style.display = 'block';
						tooltip.innerHTML = d.data.description;

						// Calculate tooltip position based on mouse coordinates or the element position
						const x = event.pageX; // or use d.x or any other appropriate value for x position
						const y = event.pageY; // or use d.y or any other appropriate value for y position

						tooltip.style.left = `${x}px`;
						tooltip.style.top = `${y}px`;
					})
					.on('mouseout', () => {
						const tooltip = document.querySelector('.tooltip');
						tooltip.style.display = 'none';
					});
			};
```

Then I finally found the answer on stack overflow: tooltips dont show after a transition....
[tooltip not showing](https://stackoverflow.com/questions/22645162/d3-when-i-add-a-transition-my-mouseover-stops-working-why)

Then I edited my code and now it did work! Finallyyyy

```js
// Append rectangles to the enter selection
				const rects = enterSelection
					.append('rect')
					.attr('fill', (d) => (d.data.gender === 'f' ? 'pink' : 'lightblue'))
					.attr('stroke', 'var(--primary-color)')
					.attr('x', (d) => parentLeafX0 + d.x0)
					.attr('y', (d) => parentLeafY0 + d.y0)
					.attr('width', 5)
					.attr('height', 5)

				rects
					.transition()
					.duration(2000)
					.ease(d3.easeBackInOut)
					.attr('width', (d) => d.x1 - d.x0)
					.attr('height', (d) => d.y1 - d.y0)
					.attr('rx', '5px')
					.attr('ry', '5px')
					.style('stroke', 'transparent');

				rects
					.on('mouseover', (event, d) => {
						const tooltip = document.querySelector('.tooltip');
						tooltip.style.display = 'block';
						tooltip.innerHTML = d.data.description;

						// Calculate tooltip position based on mouse coordinates or the element position
						const x = event.pageX; // or use d.x or any other appropriate value for x position
						const y = event.pageY; // or use d.y or any other appropriate value for y position

						tooltip.style.left = `${x}px`;
						tooltip.style.top = `${y}px`;
					})
					.on('mouseout', () => {
						const tooltip = document.querySelector('.tooltip');
						tooltip.style.display = 'none';
					});
```

**So happy with my tooltip, see the result. Isnt it stunning?**

![image](https://github.com/Juul03/ID-tech-track-23-24/assets/118166691/45129560-71eb-4fb5-8c13-4d74af1089eb)


