# Platform

Current mockup was designed and developed on the **Meteor - JavaScript Development Platfrom**

Stack used:

* HTML5
* CSS3
* Meteor
* Meteor packages (Bootstrap, FontAwesome)
* BlazeJS
* jQuery
* Slick package (http://kenwheeler.github.io/slick/)

Working WebApp is available here: https://nikita-pizza.herokuapp.com/

# How to install and use

1. Install Meteor using commands from official website: https://www.meteor.com/install
2. Download ZIP-archive or clone this repo to your local machine
3. Navigate to this repo `$ cd pizza-mockup`
4. Run `$ meteor npm install`
5. Start meteor `$ meteor`

# Structure

`.meteor` folder contain Meteor core files and packages

`client` folder contain HTML file that used only for `<head>` information, and JS file that used to wire all imports and stylesheets, and attach reactive router to the HTML element `BlazeLayout.setRoot('body');`

`imports` folder contain many folders, but I will highlight only those in use:

* `imports/startup/client/` folder contain a file called `routes.js`. This file is responsible for wiring all the routes within this WebApp:

First of all you have to import router packages and JS files that relate to the pages:

```
import { FlowRouter } from 'meteor/kadira:flow-router';
import { BlazeLayout } from 'meteor/kadira:blaze-layout';

import '../../ui/layouts/body/body.js';
import '../../ui/pages/pizza/pizza.js';
import '../../ui/pages/not-found/not-found.js';
```

Secondly, you need to specify routes, e.g. route for Pizza page:

```
FlowRouter.route('/', {
  name: 'pizza',
  action() {
    BlazeLayout.render('App_body', { main: 'pizza' });
  },
});
```
This code indicates that route `/` will render layout called `App_body` and the template within it called `pizza`.

* `imports/ui/components` folder contain folders of various components. Components such as `navigation`, `footer` and others can help you in the WebApp structuring. Let's consider and example: within the `components/footer` folder we can find 2 files: `footer.html` and `footer.js`. `footer.html` contain the following code:
```
<template name="footer">
  <div class="content content-full mt-30">
    <div class="row margin-b">
      <div class="col-6">
        <h4 class="text-footer">Pizza made just for you.</h4>
        <h4 class="mb-15" style="color: #333;">By the slice.</h4>
        <p class="par-footer mb-20">Because you deserve more than pizza<br />made for no one in particular.</p>
        <img class="image-footer-1" src="img/pizzacat.jpg" alt="" />
      </div>
      <div class="col-6">
        <img class="image-footer-2" src="img/pizzaguy.jpg" alt="">
      </div>
    </div>
  </div>
</template>
```
What is interesting here: firstly `<template name="footer">` - this is the Blaze template syntax. It used to insert the code inside the `<template>` tag to any place (Described further). Secondly class-based CSS approach even to simple styling: `mt-30` equals to `style="margin-top: 30px"`, therefore instead of using `style="margin-top: 30px"` everywhere, we can define it once and use it as a class in our code. Thirdly Bootstrap `row` and `col` syntax - used to assign a proper layout in various screen resolutions.

* `imports/ui/layout` folder folder and files related to the WebApp layout: `body.html` and `body.js`. `bode.html` file contain the following code:
```
<template name="App_body">
  {{> Template.dynamic template=main}}
</template>
```
This is default Blaze code for layout. Previously we used it to assign a proper route to the WebApp.

* `imports/ui/pages` folder contain folders of various pages. In this WebApp I have 2: Pizza and Not-found. Pizza folder contain 2 files: `pizza.html` and `pizza.js`. Let's consider `pizza.js` code first: as you can see first is starts from importing HTML page and components that I've described before:
```
import './pizza.html';

import '../../components/navigation/navigation.js';
import '../../components/pizza_view/pizza_view.js';
import '../../components/moments/moments.js';
import '../../components/footer/footer.js';
```
Secondly I'm using `onRendered` Meteor method to trigger the JS inside when the page renders:
```
Template.pizza.onRendered(function() { });
```
Thirdly within this `onRendered method` you can find a JS code that responsible for configuring and running Slick Carousel:
```
var uiHelperSlick = function() {
  $('.js-slider').each(function() {
    var piz = $(this);
    piz.addClass('js-slider-enabled');
    piz.slick({
      arrows: piz.data('arrows') || false,
      dots: piz.data('dots') || false,
      slidesToShow: piz.data('slides-to-show') || 1,
      slidesToScroll: piz.data('slides-to-scroll') || 1,
      centerMode: piz.data('center-mode') || false,
      autoplay: piz.data('autoplay') || true,
      autoplaySpeed: piz.data('autoplay-speed') || 3000
    });
  });
};
```
Now let's check `pizza.html` file:

```
<template name="pizza">
  <div id="page-container" class="main-content-boxed page-header-fixed">
   {{> navigation}}
     <main id="main-container">
       {{> pizza_view}}
       <div class="bg-angle bg-pattern">
        <div class="bg-icons">
          {{> moments}}
          {{> footer}}
        </div>
        <div class="bg-white bottom-white"></div>
      </div>
    </main>
  </div>
</template>
```
This is basically the entire Pizza page. As you can see here I used some weird code: `{{> navigation}}`, `{{> pizza_view}}`, `{{> moments}}` and `{{> footer}}`. This code looks pretty much like handlebars, but no, this syntax represent Blaze templates (that I've described before) and `{{ }}` syntax called spacebars. These names: `navigation`, `moments`, etc. are just the names of components' templates. What this code exactly do? It just inserts out components to page. Pretty simple, but very convenient. This code force you to think about your WebApp as a combination of various components, like in React.

* `imports/ui/stylesheets` folder contain original CSS and minified CSS files: `pizza.css` and `pizza.min.css`. From interesting moments here: I used CSS3 styling for the Bootstrap rows, cols and offsets, responsive `@media` rule for better responsiveness as well as `display: none`, `display: inline`, `display: block` properties for displaying or hiding blocks in different screen resolutions.

`publuc/img` folder contain images for this WebApp

`server` folder contain only 1 file `main.js` which is responsible for attaching `server` and `both` folders from `imports` folder. But not in use in this case, because there is no server side code.


***

### P.S.

Thank you for reading this short documentation. If you have any questions, please drop me a line using "Contact me" form in my portfolio https://vancoder.me