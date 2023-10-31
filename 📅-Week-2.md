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

Struggles with git bash, didnt excecute the command and gives a lot of errors. Tried it in powershell and that did work!

Daarna: d3 installeren en een barchart porberen te plotten van voorbeeldcode

Barchart importeren lukte eerst niet, Code werd ook niet gecolor coded. Toen maar barchart gelijk op de pagina gezet, dat lukte wel. Toen de svelte extensie toegevoegd

Achter gekomen dat import met hoofdletter moet en de tag op de pagina ook, ander ziet hij het als een html element. Dat gefixt en toen werkte het!
