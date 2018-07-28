This page documents my internal debates about issues related to the explainer page.

## Serving multiple html pages in one html page
Script files are not getting attached to the body. 
Though you could have objects for each landing page, and add remove script and style tags as you please?

#### Reqs
* landing-page
* character-pick
* sketches

Each html page should have an object with script tag + style arrays.

```js
- load_resources.js
- - - loadLandingPage()
- - - loadCharacterPick()
- - - loadSketches()
- - - once all of them load show the main page
```

