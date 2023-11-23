# Class - Danny de Vries - sync/async
<img src="https://github.com/Juul03/ID-tech-track-23-24/assets/118166691/2c35a0f9-da98-49ec-a322-a6e090477103" width="45%" alt="Notes Danny sync/async"/>
<img src="https://github.com/Juul03/ID-tech-track-23-24/assets/118166691/4e811f46-03a7-407d-b1ad-5a06c1c89b00" width="25%" alt="Notes Danny sync/async"/> 


## Configure scss in sveltekit
To write shorter and more compact css, I wanted to use Scss for my styling. To configure scss in a sveltekit application, the following steps need to be done:

1. Install scss and svelte pre-process
```bash
npm install --save-dev svelte-preprocess sass
```

2. Configuration
Next, configure SvelteKit to use SCSS preprocessing by modifying the "svelte.config.js" file. It will look something like this:
``` js
import preprocess from 'svelte-preprocess';
import adapter from '@sveltejs/adapter-auto';

const svelteConfig = {
  preprocess: preprocess({
    scss: {
      // Your SCSS/SASS options go here
      // For example:
      // includePaths: ['src', 'node_modules'],
    },
    // Other preprocessors or options can be added here if needed
  }),
  // Other configurations for SvelteKit can be added here
};

const adapterConfig = {
  kit: {
    adapter: adapter(),
    // Other SvelteKit adapter configurations if needed
  },
};

export default {
  ...svelteConfig, // Spread the Svelte preprocess configuration
  kit: {
    ...adapterConfig.kit, // Spread the adapter configuration under 'kit'
    // Other SvelteKit configurations can be added here if needed
  },
};
```

3. Use scss on a page
Define the style language in the style tag to use scss on +page.svelte

``` html
<style lang="scss">
  p {
    color: red;
    
    a {
        background: green;
    }
  }
</style>
```

## Class - Rijkswaterstaat
<img src="https://github.com/Juul03/ID-tech-track-23-24/assets/118166691/c49a9036-5c9d-4af1-8b6d-38c561f500ad" width="45%" alt="Notes rijkswaterstaat"/>

## Data editing
All the in my dataset have a description that describes the incident that happened. The only problem with the descriptions is, that those are all handwritten and not formatted by the same structure. All are unique so it is hard to filter and count the same incidents at this point. To fix that, I wanted to add a short description key, which should consists of 1-2 words that describes the type of incident.

In my csvToJsonFile, I added a new function to loop over the long descriptions and find keywords. So in the following code, every description that contains "Feeling Dizzy" and 'Motion Sickness' will get 'dizziness' as the value of their Short description attribute.

```js
// Function to get short description based on keywords
const getDescriptionShort = (description) => {
	const keywordMapping = {
		"dizziness": ['Feeling Dizzy', 'Motion Sickness'],
		unconsciousness: 'Unconsciousness'
		// Add more keywords and their corresponding short descriptions as needed
	};

	for (const keyword in keywordMapping) {
		if (Array.isArray(keywordMapping[keyword]) && keywordMapping[keyword].some(key => description.toLowerCase().includes(key.toLowerCase()))) {
			return keyword;
		}
	}
	return 'Other';
};
```

At first, it was kinda hard to define which words were all used in the dataset of course. So a lot of short descriptions ended on "other". I solved that to use the search option in the converted dataset and searched for "Other". Then I read the description and decided which keyword fits the best for that situation and added it in my csvToJsonConverter file. After doing that and running the converter again, a lot of short descriptions were defined anything better than "other". I kept doing this untill I only had 4 "others" left, those were really others, because the description was so short, I couldnt figure out what had happened. Examples: "Knee", "fx pelvis"

<img src="https://github.com/Juul03/ID-tech-track-23-24/assets/118166691/81cd6645-1b7f-44a3-a769-a23a35715cd4" width="45%" alt="precisisng keywords, search for others and define the undefined ones"/>



