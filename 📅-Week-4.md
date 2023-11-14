# Class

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
