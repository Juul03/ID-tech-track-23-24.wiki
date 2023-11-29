# Reflection
## **What could have gone better**
**Things I want to do that are not really necessary**
* Improve the styling - The current styling and design lack refinement and don't adhere to optimal design principles. For instance, it would significantly enhance the user experience to present the most probable incident prominently on the screen rather than in its current small text format. During the development of this project, my primary focus was on mastering the use of D3 and Svelte, rather than emphasizing design aspects.

I intentionally prioritized learning technical functionalities in this project, assuming it would be more beneficial to grasp these skills at this stage. With the expectation that in future projects, I can collaborate with designers to enhance the design elements. Having a solid grasp of the technical side now allows me to collaborate more effectively with designers in the future, ensuring smoother integration of their designs with the functional components I develop.

**Things I want to do that there was no time for:**
* Adding a tooltip that shows the user the specific description of each incident (enrichen the experience)
* Adding transition with enter, update and exit

In the beginning of the project, I really focussed on getting the csvToJsonConverter working so I could make my form to match the incidents working. Maybe I could have practiced a bit more with d3 as well, so the rest of the project would have been a little less stressfull.

## **Where am I proud of?**
**csvToJsonConverter**

The csvToJsonConverter stands out as one of the key components in this project. It required considerable effort to refine, but it proved invaluable in transforming my data file into a format perfectly suited for the application's use. Among the most impactful functionalities developed here is the description filter. This particular filter made long handwritten and varied descriptions into concise, single-word descriptions. Consequently, it became possible to identify the most frequently occurring incident for each age group and gender.

**Treemap in the treemap**

It was a big struggle to make the full treemap, but when it finally succeded, I wanted it to be possible to click on a leaf of the treemap and see all the specific incidents reported for that incident type. At first I tried playing a little with the full treemap, to know a little better which element does what. After I was comfortable, I tried to make the childleaves in the leave, so basically creating a treemap in a treemap! And a lot of trying and crying further, finally it worked!

**Vercel deployment**

Ow man, what a struggle was this! When I run the build on my computer locally, no errors occured, so I thought that everything was fine. When deploying the application on vercel, it struggles with the styling. This was a real struggle and I finally managed to fix it by looking back at a previous project I made. I almost thought that I was not going to make it on time, but luckily I fixed it!

I'm incredibly proud of all the progress I've made. This project was a significant learning experience, especially with d3 and SvelteKit, which were entirely new to me. While I've gained a lot of new insights, there's still so much more to explore and learn about these technologies! I'm eagerly anticipating the next project where I'll have the opportunity to collaborate with designers. I'm excited to bring their designs to life and integrate them seamlessly into my coding work.