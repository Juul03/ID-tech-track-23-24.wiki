#  Class
Theory:
* Github is a platform based around git, it is not the same
* Bundlers are great for increasing the performance by minifying files in lots of different possible ways

## Sveltekit vs Vite
### SvelteKit:
Teacher is a big fan of Sveltekit, Easy to integrate with frameworks later on, such as Vue and React. Vite is a bit more complex with bitter projects

Pros:
* Performance: SvelteKit leverages Svelte's compiler to produce highly optimized and efficient code. It focuses on creating small and fast bundles, resulting in performant applications.

* Simplicity: SvelteKit simplifies the development process with its straightforward syntax and structure. Its file-based routing and components offer an intuitive way to build applications.

* Server-Side Rendering (SSR): SvelteKit provides built-in support for SSR. It efficiently renders initial content on the server, contributing to better SEO and faster initial page loads.

Cons:
* Newer Ecosystem: As a relatively newer framework, SvelteKit might have a smaller ecosystem compared to more established frameworks like React or Vue. This can lead to a shortage of third-party plugins and tools.

* Maturity and Stability: As with any new technology, SvelteKit might still be evolving, leading to potential changes in APIs or features, which could impact projects.

* Learning Curve: Although Svelte's simplicity is a strength, it might take time for developers more accustomed to other frameworks to adapt to Svelte's different approach to building components and managing state.

### Vite
Pros:
* Build Speed: Vite's unique development server leverages native ES Module imports to offer extremely fast build times, even for large-scale projects. This rapid build process accelerates the development workflow.

* Flexible Configuration: Vite is highly configurable, allowing developers to customize the development setup as needed. It provides flexibility in choosing tools and configurations to match specific project requirements.

* Built-in Support for ES6 Modules: Vite natively supports ES6 Modules, enabling developers to use modern JavaScript features without the need for complex configurations.

Cons:
* Early-Stage Tool: While Vite has gained significant traction, it might still be considered less mature compared to more established tools like Webpack or Rollup. Consequently, it might not have as extensive a community or set of plugins.

* Compatibility: While Vite's native ES Module support is a strength, it might require polyfills or transpilation for projects needing support for older browsers that do not fully support ES6 Modules.

* Complexity for Larger Projects: Vite's simplicity can be advantageous, but it might become challenging to manage larger projects where extensive configuration or complex setups are required.


## Conclusion
In summary, SvelteKit's simplicity, performance, and comprehensive features make it an attractive choice for beginners, such as me. It offers an efficient learning curve and an opportunity to work with modern and performant technology from the start of my web development journey.

# Sveltekit installation
When trying to install Sveltekit, I run into a couple of problems. At first, when I entered the following command, I received an error back in git bash:
``bash
$ npm create svelte@latest my-app
``

![image](https://github.com/Juul03/ID-tech-track-23-24/assets/118166691/3bde2e6c-0899-4752-9598-eb69df479cf5)

After trying a couple of times, chatgpt advised me to run the command in another CLI, such as powershell. I tried it and it did work!

Okay, sveltekit is installed, now I need to make a bar chart for just a test. I used [the following bar chart code](https://svelte.dev/examples/bar-chart) on the Svelte website to generate a barchart

This chart needed d3 to function. So I run the command:
```bash
npm install d3
```
I copied the code of the barchart and pasted it in the components folder. When I tried to import it on the page, it didnt work. And I couldn't figure it out at first. Then I pasted the whole barchart directly on the page, to see if something is wrong with the code itself, that was not the case. Then it should be error I caused. 

Now it also appeared that the svelte code wasn't color coded in Visual Studio Code, so I couldnt really see the errors etc. I installed the extension for svelte and now the problem appeared in the error console:
"Components which don't start with a capital letter, will be seen as a html element"

So that was the problem I was facing. I fixed it by adding a capitalized letter and the barchart showed up!

**Wrong**
```svelte
<script>
	import testBarchart from '../components/test.svelte';
</script>

<testBarchart/>
```
**Right**
```svelte
<script>
	import TestBarchart from '../components/test.svelte';
</script>

<TestBarchart/>
```

In addition, I added a general styling css in the static map and changed the font-family and background color. To adjust the styling of the barchart, I changed the styling in the component itself. This lead to this beautiful datavisualisation:

<img src="https://github.com/Juul03/ID-tech-track-23-24/assets/118166691/d186a908-0ebe-4b77-8101-d0e478e93e2c" width="60%">

## Things I have learned to remember
* Use powershell if bash fucks you up
* Use a capitale letter as the first letter when naming import components

# Questions
* Do I need to make a folder in my "tech-track-23-24" repository (f.e. "my-app") to run my svelte in there, or do I need the whole repository to be the svelte app?


# 🧑🏾‍🤝‍🧑🏼 Target Audience
The incident matcher is an application whereby people who are in for a laugh can match the type of incident they are most likely to overcome when attending to Disney/Universal studios Orlando, Florida.

The target Audience is a little complicated in this case, because it could be almost every age group and gender. What is important, is that it must attract people with a certain kind of humor, who find it funny that incidents happen to people, even if they sometimes are not that funny, such as a heart failure.

First and foremost, I want to clarify that this application is not intended to make light of or mock individuals who have experienced real incidents. Such incidents are serious and deserve our respect. This application is solely created for entertainment purposes.

# 🍃 Look and feel
To get that Disney feel, I absolutely had to use the Waltograph Disney typography.

<img src="https://github.com/Juul03/ID-tech-track-23-24/assets/118166691/531713f2-dd02-4c00-99df-cd2f607212f8" width="25%" alt="Waltograph"/>

I wanted it to have the feel of disney, So I tried to find a color pallet with the following moodboard:

<img src="https://github.com/Juul03/ID-tech-track-23-24/assets/118166691/d715b0c5-6176-4af9-802a-eb0e5b2ba150" width="25%" alt="Disney castle"/>
<img src="https://github.com/Juul03/ID-tech-track-23-24/assets/118166691/42c302b2-4dde-4eed-aa1f-b726d4b60abc" width="20%" alt="Disney castle"/>
<img src="https://github.com/Juul03/ID-tech-track-23-24/assets/118166691/19e7f16c-0457-474a-a5ef-bf0fe6ba2cab" width="20%" alt="Mickey Mouse"/>
<img src="https://github.com/Juul03/ID-tech-track-23-24/assets/118166691/0624efd0-0ee2-4c98-9bc6-deda4c6f75d6" width="25%" alt="Mickey Mouse and pooh"/>

I ended up seeing a lot of darker blues and some lighter beige colors. I thought those would be the best combination to get that disney feel, but also create a balance and contrast between the darker and lighter colors. I searched on google for the colorhunt website and found this beauty:

<img src="https://github.com/Juul03/ID-tech-track-23-24/assets/118166691/231f0f9d-1f87-4b58-bd63-3262a8dd4ffa" width="25%" alt="color pallet"/>

[Colorhunt](https://colorhunt.co/palette/1926553876bfe1aa74f3f0ca)

# ✌️ Main interactions
Things the user should be able to do:
* Filter through the data in a playfull and meaningfull way
* Filter on an age group interval (rather than a specific age)
* Click on data for more information about the specific incident

# 🎨 Interface
I do not have a design for the way the page should look like. I design while coding. The interface should include the following aspects:
* A form that lets the user fill in their age and gender
* A slider which let the user select an age or incidentyear between 2002 and 2022 by interval
* A big visualisation that shows the incidenttypes hierarchically, maybe in a bubbleplot, maybe a treemap



