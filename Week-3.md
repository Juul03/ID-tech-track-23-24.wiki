# Class
This week started with an introduction to d3 and exploring options with a barchart.

## Setting up the environment
To get started with the basics of d3, I tried to set-up a mini boilerplate that makes it easy and lightweight to practice with little aspects. 
I used the following set-up:

![testbarchart set-up](https://github.com/Juul03/ID-tech-track-23-24/assets/118166691/ee65cbf0-dad6-4104-9256-a85ee0f9daf2)


Naturally, I wanted to use d3, so i tried to import it in my script.js with the following code:
```js
import * as d3 from 'd3';
```
This didn't work, because there is no server

After that, I tried with the specific path
```js
import * as d3 from 'node_modules/d3/dist/d3.js';
```
That didn't work either, still because of the server

The teacher (Vincent Vijn) was really smart and came up with a solution. By adding the following code in the HTML document:
```html
    <script src="node_modules/d3/dist/d3.js"></script>
    <script src="scripts.js"></script>
```
Now the module is accesible in the javascript file.

Later on, it could be even fancier, by changing the code in the HTML document to this:
```html
<script type='module' src="scripts.js"></script>
```
and just use the import statement in the js file as usual, but with the specified path:
```js
import * as d3 from 'node_modules/d3/dist/d3.js';
```

And with that being said, the following barchart was created with this code using the d3 library:
```js
const dataArray = [10, 30, 80, 50, 25, 60];

// Get the SVG width
const svgWidth = parseInt(d3.select('#svg').style('width'), 10);

// Select the SVG and bind the data
const rects = d3.select('#svg')
  .selectAll('rect')
  .data(dataArray)
  .join('rect')
  .attr('x', (d, i) => (i * (svgWidth / dataArray.length)))
  .attr('width', svgWidth / dataArray.length - 10)
  .attr('y', 10) // Define 'y' position
  .attr('height', d => d)
  .attr('fill', 'blue')
  .attr('stroke', 'black');
```

**The endresult**

<img src="https://github.com/Juul03/ID-tech-track-23-24/assets/118166691/76f99987-9c58-42a1-848b-1f3340bd6c49" height="600px">

## Step 2 - Scaling and axes
On the next class, we focussed on scaling a chart. Scaling is usefull because:
1. Data is flexible, so your chart should be too
2. Big differences in data should not be an issue
3. You shouldn't try to make the data fit in the area, the code should do it for you

To practice with scaling, I upgraded my barchart with:
* Coloring the data values with colorscalelinear and a colorscaleQuant
* Adding a y-scale
* Adding a x-scale
* Adding axis on x (scaleband) and y (scalelinear)
* Scaling the data (with the y and x scale) 
* Defining the steps of the ticks
* Adding a dotted line on the y-axis

**Endresult**

<img src="https://github.com/Juul03/ID-tech-track-23-24/assets/118166691/ef3f0dd8-e17e-4dd8-9218-6de232e2cdfc" width="50%">

The code: [https://codepen.io/Juul03/pen/dyavZdr](https://codepen.io/Juul03/pen/dyavZdr)

# Trying to convert my csv to json
My original data is a csv file. I wanted to convert it to JSON and tried 2 different things
1. Use google spreadsheets to generate an API
2. Make a csv converter in my application

## Idea 1 - Use google spreadsheets to generate an API
With app-scripts, it should be possible to generata a weblink and deploy a little webapp which makes it possible to fetch the data in the same way you can fetch data from an API. I used the following code in appscripts:

```js
function getDataAsJSON() {
  var sheet = SpreadsheetApp.getActiveSpreadsheet().getActiveSheet();
  var data = sheet.getDataRange().getValues();

  var headers = data[0];
  var result = [];

  for (var i = 1; i < data.length; i++) {
    var obj = {};
    for (var j = 0; j < headers.length; j++) {
      obj[headers[j]] = data[i][j];
    }
    result.push(obj);
  }

  var output = ContentService.createTextOutput(JSON.stringify(result));
  output.setMimeType(ContentService.MimeType.JSON);
  output.setHeader('Access-Control-Allow-Origin', '*'); // Allowing access from any origin

  return output;
}
```
I struggled with getting acces to my data.  When I fetched it, I got errors that I was not allowed to see the data, therefore I had set the rights to everyone in the deployment. Chatgpt gave the option to add the last three code lines to the code and try it again. That didn't work either, so I gave up and looked for a different and more easy solution.

## Idea 2- Make a csv converter in my application
I thought it might be possible to make a little script in my application itself that converts the csv file on my computer to a usable JSON.

Step 1 - Add the csv file to the project
To have acces to the csv file, I downloaded it on my computer. After that, I added a "data" directory in my "static" directory and added the file in there.

Step 2 - Create a converter
In the application directory, I added a "scripts" directory and added a file named : csvToJsonConverter.js and added the following code:
```js
import csvtojson from 'csvtojson';
import { writeFile } from 'fs/promises';

const csvFilePath = 'my-app/static/data/data.csv';

csvtojson()
  .fromFile(csvFilePath)
  .then((json) => {
    // Save the JSON data to a file
    writeFile('my-app/src/data/output.json', JSON.stringify(json, null, 2))
      .then(() => {
        console.log('Conversion completed. JSON data saved to output.json');
      })
      .catch((err) => {
        console.error('Error writing the file:', err);
      });
  })
  .catch((err) => {
    console.error('Error:', err);
  });

```

I run the script by putting the following code in my terminal:
```bash
node my-app/scripts/csvToJsonConverter.js
```

This could be shorter when the terminal directory is changed to the "scripts" directory. If so, I use the following (shorter) code:
```bash
node csvToJsonConverter.js
```

# Final idea generation
At first, I wanted to focus on weird or stupid incidents in Disney/Universal Orlando. After having a closer look at my dataset, I discovered that the type of incidents are mostly not that weird and they are all described differently, which makes it hard to filter the odd ones out. Now I needed a new and more specific idea. I came up with the following two ideas:
1. Focus on type of incidents happening over the years. Make it interactive by letting the user choose to see the type of accidents or the theme of the park/ rides. Also make a filter option to filter on incidents which happened to people with a pre-existing condition **Charttypes** - Steamgraph or linechart

**First visual sketches**

<img src="https://github.com/Juul03/ID-tech-track-23-24/assets/118166691/73e917d3-d228-445b-a39d-05079f39646e" width="25%">

2. Focus on (type of) incidents per gender. Show which type of incidents happen the most on male and female, also consider showing the age group. Make it interactive by filtering on different rides, themes.

**First visual sketches**

<img src="https://github.com/Juul03/ID-tech-track-23-24/assets/118166691/0715fbfc-4e8a-4e89-88ec-108166a019f3" width="25%">
<img src="https://github.com/Juul03/ID-tech-track-23-24/assets/118166691/7702914b-a965-4a41-b689-b835528cf42f" width="25%">

## Chosen Idea
**Difference in type of incidents between Male and Female guests in the Walt Disney World/Universal of Orlando between 2002 and 2022**
Goals of the visualisation:
* Show the difference in type of incidents between male and female
* Show which gender/age groups are most likely to have a type of incidents
* Make it engaging by letting the user interact with the data

Interaction idea 1 - Fill in form
When you first land on the page, the user is asked to fill in their gender and age group. When selected, the user gets to see which incident is most likely to happen to him, in which ride and in which theme of the park.
Example: "You are most likely to _break your hip_ in the _Toy Story Midway Mania_ in _Hollywood Studios_. Wanna see more incidents that are likely to happen to you?"

Note: Make it possible to change the ride or theme manually on the second screen. This makes it possible to explore more data and let the users who are more familiar with the themes and rides choose the ones they are the most exited about.

# Robert Spier - Interactive d3
<img src="https://github.com/Juul03/ID-tech-track-23-24/assets/118166691/a2a1833b-f07b-46c5-8070-6b388427c896" width="45%" alt="Notes Robert Spier interactive d3" />

