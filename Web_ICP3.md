# In-Class Programming - 3

## Description: 
Bootstrap's basics, especially the Grid Layout in Bootstrap, the fundamentals of RWD (Responsive Web Design), and some JavaScript.

## Introduction:
The purpose of this lesson is to utilize Bootstrap, specifically Grid Layout, to develop a responsive web page and Javascript to create a dynamic web page. The first task involves the development of a responsive web page with Bootstrap Grid Layout. The second task is to develop a dynamic web page using Javascript to build a Rock, Paper, Scissors game.

**Task 1: Rock, Paper, Scissors**

The purpose of this task is to build a Rock, Paper, Scissors game through a dynamic web page using Javascript.

1. Build the game of rock paper scissors using JavaScript
2. A basic UI with buttons will be necessary
3. Hint: You can use a random number generator and conditional statements to build the application(by comparing the numbers)

**Task 2: RWD (Responsive Web Design)**

The purpose of this task is utilize the components of Bootstrap Grid Layout for a Responsive Web Design.

1. Create a page that looks like the below mockup
2. Download the starter code(source code)
3. Follow the TODO instructions in the 'input.html' file
4. Make the page responsive and check its responsiveness as the screen size increases or decreases
5. The font in the mockup looks different from what we have in the code now
6. Find the closest possible font to the one in the mockup and replace the existing font with it (Hint: Visit https://fonts.google.com/ and look for "Play," "Rambla," "Lato," "Orbitron." One of them might be the font we need!)
7. Two colored squares and their respective hexadecimal numbers are given on the left side serve as only a reference for the colors used for the text content in the mockup
8. They are not a part of the final page that we build. Make the page as close as possible to the mockup. You can use your images, though.
9. Mockup: Link to the mockup (in the case below image is not clear)

## Video Link: 

## Task 1: Rock, Paper, Scissors

[HTML Source Code](https://github.com/Kalyani1309/WebMobile-2021Fall/blob/main/2021Fall-Web/Web_Lesson3/Source/Task1/index.html)

[JavaScript Source Code](https://github.com/Kalyani1309/WebMobile-2021Fall/blob/main/2021Fall-Web/Web_Lesson3/Source/Task1/script.js)

[CSS Source Code](https://github.com/Kalyani1309/WebMobile-2021Fall/blob/main/2021Fall-Web/Web_Lesson3/Source/Task1/style.css)

The first step was to import Bootstrap, link custom CSS file and JavaScript file at the bottom of the body:
```html
<!-- Adding Bootstrap’s compiled CSS and JS to project.-->
    <link rel="stylesheet" href="https://stackpath.bootstrapcdn.com/bootstrap/4.3.1/css/bootstrap.min.css" 
          integrity="sha384-ggOyR0iXCbMQv3Xipma34MD+dH/1fQ784/j6cY/iJTQUOhcWr7x9JvoRxT2MZw1T" crossorigin="anonymous">
    <script src="https://stackpath.bootstrapcdn.com/bootstrap/4.3.1/js/bootstrap.min.js" 
            integrity="sha384-JjSmVgyd0p3pXB1rRibZUAYoIIy6OrQ6VrjIEaFf/nJGzIxFDsf4x0xIM+B07jRM" crossorigin="anonymous"></script>
    <!-- Add custom styling -->
    <link rel="stylesheet" type="text/css" href="style.css">
    .
    .
    <script src="script.js"></script>
```

Next was the creation of the body that simply included the Bootstrap container and a divider for messages and another for buttons to be populated from the JavaScript.
```html
<div class="container">
    <!-- These dividers will be manipulated by scripts -->
    <div id="rps_messages"></div>
    <div id="rps_buttons"></div>
</div>
```


```html
```


```html
```

```html
```

The Start page looks like the following and leads to the results page when the user selects either rock, paper or scissors:

![1](https://github.com/Kalyani1309/WebMobile-2021Fall/blob/main/2021Fall-Web/Web_Lesson3/Documentation/1.JPG)

The results page looks like:

![2](https://github.com/Kalyani1309/WebMobile-2021Fall/blob/main/2021Fall-Web/Web_Lesson3/Documentation/2.JPG)


## Task 2: RWD (Responsive Web Design)

The resulting web page appears as the following and is responsive to window resizing:

![3](https://github.com/Kalyani1309/WebMobile-2021Fall/blob/main/2021Fall-Web/Web_Lesson3/Documentation/3.JPG)

The screenshot which shows the webpage is responsive:

![4](https://github.com/Kalyani1309/WebMobile-2021Fall/blob/main/2021Fall-Web/Web_Lesson3/Documentation/4.JPG)