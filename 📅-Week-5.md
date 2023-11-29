# Class - Geospatial data
Good to know:
* Countryborders are not the same on every map, because not all country aknowledge the existence of some countries
* Choose a map that matches your data set, there are lots of maps to find which match with the CBS datasets for example.

# Class - Data type Date
Good to know:
* There are lots of different date types, not only the American or English way, but also some people counting from the Creation of earth
* The number of the month in a date object is defined in the same way as the position in an array. So the 0th month is the first: january
* A date object is calculated in milliseconds from some date in 1970. Why? Because the thought it was usefull
<img src="https://github.com/Juul03/ID-tech-track-23-24/assets/118166691/06b569de-d347-4c59-bcc1-65ddc72ccdc1" width="45%" alt="dateexcercise"/>
<img src="https://github.com/Juul03/ID-tech-track-23-24/assets/118166691/d7975fd0-7fcc-49be-bba0-32b255de08e6" width="25%" alt="notes date"/>

# Concept defining
Now finally the form is working properly and the data is shown to the user, it is time to make a real datavisualisation. The user fills in their age at the beginning. I want a second datavisualisation that shows the type of incidents for their age group. To achieve this, I want a slider which selects their age group at first, which is calculated by getting the interval of their age minus 5 years and their age plus 5 years. If the user wants to explore more different age groups or broader, they can adjust the slider by themselfs.

## Creating the slider
I knew that the input type slider existed, so at first, I tried to make the slider to have the range of ages in the dataset and wanted to set the selected age to an interval. Then I discovered that that input type did not support an interval. It is possible to have 2 sliders and combine them to get an interval, but I was looking for 1 slider. Therefore I needed an npm package:

```bash
npm install noUiSlider
```
This slider has default styling, which can be imported in the style tag (or sheet)

```html
<style lang="scss">
	@import '../../node_modules/nouislider/dist/nouislider.css';
	#slider {
        margin-top: 2.5rem;
		width: 80%;
        max-width:800px;
		height: 20px;
	}
</style>
```

Further styling on the slider in css is overwritten by the default styling. Even with an !important statement, it is not added to the objects. When defining the styling on the element itself in javascript, it is possible to add more own specific styling.

``` html
<script>
	let styleSlider = () => {
		const handles = document.querySelectorAll('.noUi-handle');
		const sliderInterval = document.querySelectorAll('.noUi-connect');

		handles.forEach((handle) => {
			handle.style.backgroundColor = 'var(--primary-color-light';
			handle.style.border = '2px solid var(--primary-color';
			handle.style.borderRadius = '50%';
			handle.style.width = '2rem';
			handle.style.height = '2rem';
		});

		sliderInterval.forEach((slider) => {
			slider.style.backgroundColor = 'var(--accent-color)';
		});
	};
</script>

```

I also want the slider to update the interval every time the user changes their age at the top form. This age is defined in another component so I needed to store it in an accesible file in the $lib. The code in the library looks like the following:

```js
import { writable } from 'svelte/store';

export const incidentData = writable([]);
export const formData = writable({
    gender: 'preferNotToSay',
    age: null
});

// Function to update formData in the store
export function updateFormData(data) {
    formData.set(data);
}
```

In the main component, import the formData and write a function that updates the formdata in the library every time it changes

```js
import { formData as formDataStore, updateFormData } from '$lib/formDataStore';

	let incidentData = [];

	let formData = {
		gender: 'preferNotToSay',
		age: null
	};

	// Function to update the formData in the store
	const updateFormDataInStore = () => {
		updateFormData(formData);
	};
```

Import the formdata in the second component and use it for the slider interval

```js
import { formData } from '$lib/formDataStore';

	const logFormDataOnChange = () => {
		// Subscribe to changes in the formData store
		formData.subscribe((value) => {
			const newAge = parseInt(value.age);
			if (!isNaN(newAge)) {
                                // Make an interval based on the age value with 5 years under and 5 years above
				const newInterval = [newAge - 5, newAge + 5];

				// Update the values of the slider
				if (slider) {
					slider.set(newInterval); // Set the new values for the slider
					ageInterval = newInterval; // Update the ageInterval variable
				}
			}

            filterDataByAgeInterval();
		});
	};

```

The endresult:

![image](https://github.com/Juul03/ID-tech-track-23-24/assets/118166691/e0e16f93-5d50-4744-a344-89e102870dfe)


## Hierarchical visualisation
The goal is to create an hierarchical visualisation, that shows the distribution of the type of incidents happened to the selected age group.


** Creating a border-radius**
I wanted to add a border radius to the appended rectangles, so It would suit better with the Disney theme and font. At first, I tried this:

```js
				g
					.append('rect')
					.attr('fill', colorForIncidents)
                    .attr('border-radius', '10px')
					.attr('stroke', 'var(--primary-color)')
					.attr('width', ({ x1, x0 }) => x1 - x0)
					.attr('height', ({ y1, y0 }) => y1 - y0)
```

That did not work, I googled it and found out that border-radius is not an attribute on a rectangle. Instead, you need to use cx and cy, to define the radius

```js
				g
					.append('rect')
					.attr('fill', colorForIncidents)
					.attr('stroke', 'var(--primary-color)')
					.attr('width', ({ x1, x0 }) => x1 - x0)
					.attr('height', ({ y1, y0 }) => y1 - y0)
                    .attr('rx', 10)
                    .attr('ry', 10)
```

** Filling the whole width **
My treemap created, but it didnt reach to the full width of the svg. I did not really no why.

<img src="https://github.com/Juul03/ID-tech-track-23-24/assets/118166691/56e076b0-4641-4535-95fa-70f2e37b7967" width="50%" alt="treemap"/>

After a lot off trying, I figured it was something with the viewbox dimensions which were the following:

```js
	const svg = d3
			.select('svg')
			.attr('width', svgWidth)
			.attr('height', svgHeight)
			.attr(
				'viewBox',
				`0, 20, ${visualisationWidth}, ${visualisationHeight}`
			)
			.attr('style', 'max-width: 100%; height: auto; font: 10px sans-serif; overflow: visible;');
```
I was trying to switch the width and height for svgWidth and svgHeight, but that didn't help either. After a long and frustrating time trying to fix it, I found out that my variables were declared wrong....They were both declared with the svgWidth, instead of also the height

```js
		const svgWidth = screenWidth * 0.9;
		const svgHeight = 500;
		const visualisationWidth = svgWidth * 0.8;
		const visualisationHeight = svgWidth * 0.8;

		//Stupid, dont do this ^
		// Rather do this 
		const visualisationHeight = svgHeight * 0.8;

```

Fixed:

<img src="https://github.com/Juul03/ID-tech-track-23-24/assets/118166691/2b35778d-e48a-498f-93f1-7231b0166c4b" width="50%" alt="fitted treemap"/>

# Deployment
<img src="https://github.com/Juul03/ID-tech-track-23-24/assets/118166691/9e409968-9f2c-4f4a-8b54-c624045e1f58" width="25%" alt="Deployment notes"/>

To test if my application survives the build, I tried by running the following code:
```bash
npm run build
```

```bash
npm run preview
```

When I tried to build my application, I got and error that my data could not be fetched. As I inspect the all the files and folders that get to the application, I could not find the output.js file either, so something was wrong there. I tried to add a line of code in the config to make the output.js file build in the application, but that did not help either:

```js
const adapterConfig = {
  kit: {
    adapter: adapter({
      // Inlclude the output.json file in the build
      assets: ['src/data/output.js'],
    }),
  },
};
```

I figured that is had something to do with the "src" directory.

Question - do I need to place the data in another directory? Or is my path just wrong when I fetch the json data?

INSERT LINK TO WEEK 6 SOLUTION

# Datavisualisatie - Daniël Staal - stichting CAS 
<img src="https://github.com/Juul03/ID-tech-track-23-24/assets/118166691/2c840080-8cc5-481f-8715-86ab8cb7340a" width="25%" alt="Daniel staal notes"/>


# Issues
I have my treemap created. Now I want it to update whenever the user uses the slider to select a different interval.

<img src="https://github.com/Juul03/ID-tech-track-23-24/assets/118166691/b30ab566-d0b6-4f27-b573-d83381cf1bf4" width="25%" alt="Code flow"/>

I needed a formula that creates the chart initially with the whole dataset, but also when the user fills in their age in the form, or slides the slider, the treemap should update to that age interval. To achieve that, I wrote an extra function that updates the chart, and also it current variables:

```js
	// Function to update the chart with filtered data
	const updateChart = () => {
		filteredIncidentData = filterDataByAgeInterval();
		filteredIncidentDataOccurences = countFilteredIncidentTypeOccurrences(filteredIncidentData);

		createChart(filteredIncidentData);
	};
```

After doing this, I found out that when the chart is updated, it draws the new chart elements above of the old ones. The visualisation was reaaaaaallly slow and it just does not need to look and work like that. I tried to figure it's cause by using the inspector. There I found out that the "g" element in the svg, which is the container of the visualisation elements, is appended to the svg everytime the chart is generated.

```js
const g = svg.append('g').attr('transform', `translate(${padding.left}, ${padding.top})`)
```

To stop that from happening, I wrote the following function, that checks if the g exists, and if not, append it, if so, do not append it and remove the elements inside it.

```js
// Check if 'g' element exists within SVG
		let g = svg.select('g');

		// If 'g' doesn't exist, create it
		if (g.empty()) {
			g = svg.append('g').attr('transform', `translate(${padding.left}, ${padding.top})`);
		} else {
			// If 'g' exists, clear its content before adding new content
			g.selectAll('*').remove();
		}
```

How to keep the color of the incident type the same, even when the data changes?
```js
// If you do this: the colors of the incicentype will be regenerated when types are growing or get added
leaf
			.append('rect')
			.attr('fill', colorForIncidents)

// Do this; in this way, you connect the data type with the color, 
// so it stays consistent even when the size changes
leaf
			.append('rect')
			.attr('fill', (d) => colorForIncidents(d.data.incidentType))

```

** Scaling the leaves **
I want the treemap to scale as a whole when the filteredData is a smaller input than the whole incidentData. In this way, you could really see the growth over the different age groups. I tried scaling the leaves by making a function. This function gets the keys of the filteredData and devides that by the maxTotalIncidents, to get a ratio

```js
		// Make the filtereddata in ratio with all incidents
		const normalizedRatioData = {}; // Object to hold normalized data
		for (const key in data) {
			// Normalize the values based on the maximum value
			normalizedRatioData[key] = data[key] / maxTotalIncidents;
		}

		// and add it to the leaves rectangles like this
		leaf
			.append('rect')
			.attr('fill', (d) => colorForIncidents(d.data.incidentType))
			.attr('stroke', 'var(--primary-color)')
			.attr('width', (d) => (d.x1 - d.x0) * normalizedRatioData[d.data.incidentType])
			.attr('height', (d) => (d.y1 - d.y0) * normalizedRatioData[d.data.incidentType])
```
Result:

<img src="https://github.com/Juul03/ID-tech-track-23-24/assets/118166691/0cb6cd1c-924b-4338-b94e-c0379b8f299f" width="45%" alt="">
<img src="https://github.com/Juul03/ID-tech-track-23-24/assets/118166691/dd8e62b0-04ed-44dc-bff5-5959b583b4de" width="45%" alt="">

The leaves scale, but the SVG (or the visualisation container g) needs to scale too, so the treemap stays compact. How? Do not know yet





