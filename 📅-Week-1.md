# 💪 Excercises
Things to remember:
* parsInt() - to convert string to integer (whole numbers)
* charAt(0) - select te first character of a word
* slice(1) - to select every character after place 1
* forEach() - to loop over the objects in an array
* .map() - to loop over the objects in an array and create a new one
* keys = Object.keys(data[0]) - to get the keys of an array
* Splitting [object, object], ex.: 
```js
// coords is a key that contains 2 values, longtitude and latitude,
// When we console.log(coords), it shows [object, object] (because of the reason above)
// If we want to show both coords, we should rewrite it:
                if (key === "coords") {
                    const latitude = person[key].lat;
                    const longtitude = person[key].long;
                    person[key] = `(${latitude},${longtitude})`;
                }
```

# 🎱 SVG
**_Scalable Vector Graphics_**

Made my first own SVG: [Rolling pool bal](https://codepen.io/Juul03/pen/wvNwPje)

<img src="https://github.com/Juul03/ID-tech-track-23-24/assets/118166691/d0984f78-9b81-41cd-9aaf-98c2e112ce13" width="10%">

## html tags you can use for shapes:
``` html
<circle/>
<rect/>
<path/>
```

## styling elements:
* cx cy - position
* stroke
* stroke-width
* rotate
* fill - fill:#00008b or fill:url('#darkgradient') --> see example below
_...and many more, but those above are the ones I used for the excercise_

## html tags you can use for styling:
```html
// Example of a radial gradient that has a lightblue spot on the top right and changes to darkblue/black
<defs>
  <radialGradient id="darkGradient" cx="100%" cy="0%" r="100%" fx="100%" fy="0%">
    <stop offset="0%" stop-color="#00008b" />
    <stop offset="100%" stop-color="#00003f" />
  </radialGradient>
</defs>
```


# 🧠 Brainstorm subjects
## Idea generation
The subject of the datavisualisation must be something exciting and fun to work on for me. The following concepts crossed my mind:
* Miffy
* Lightning McQueen (Disney's Cars)

I have also searched for some random API's on de public API list on Github for some inspiration. There I found the following subject:
* [Fruityvice - API with information about all different kinds of fruits](https://www.fruityvice.com/#1) - static

Idea: Create an interactive tool to make smoothie bowls. Select the fruits you want in it, and it appears on the screen in a visual representation of a bowl with sliced fruit. Besides, add visual information about the vitamins, calories en energy levels of the created bowl and how to make it even healthier or better! Maybe add a function were people can fill in their needs in calories, vitamins, etc. and the desktop generates a bowl that suits your needs. 
* [TheCocktailDB - API with cocktail recipies](https://www.thecocktaildb.com/api.php) - static
* [Disney - API with info about Disney movies and characters ](https://disneyapi.dev/) - static - unfortunately not working anymore
* [Disney world incidents - csv](https://www.kaggle.com/datasets/aaronjones32/universalwdw-incident-data-20022022) - static

Idea: Create an interactive map that shows the incidents over time. The map shows the theme park with the different districts and colors darker in the aerias where more incidents seem to happen. Possible to click a play button so you can see changes happen over the year. Also add a filter system to filter on the type of incidents, such as "broken something", "dizzyness", "vommitting", "death" etcetera. Besides that, show graphs of different age groups and what type of incidents occure the most on them. Also, on which attraction do most incidents happen? Which accidents lead to death and why?

# 🧑🏾‍🤝‍🧑🏼 Target Audience
The incident matcher is an application whereby people who are in for a laugh can match the type of incident they are most likely to overcome when attending to Disney/Universal studios Orlando, Florida.

The target Audience is a little complicated in this case, because it could be almost every age group and gender. What is important, is that it must attract people with a certain kind of humor, who find it funny that incidents happen to people, even if they sometimes are not that funny, such as a heart failure.

First and foremost, I want to clarify that this application is not intended to make light of or mock individuals who have experienced real incidents. Such incidents are serious and deserve our respect. This application is solely created for entertainment purposes.

# 🍃 Look and feel
To get that Disney feel, I absolutely had to use the Waltograph Disney typography.

# ✌️ Main interactions
# 🎨 Interface
