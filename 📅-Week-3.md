# Class
This week started with an introduction to d3 and exploring options with a barchart.

ADD WORK HERE 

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