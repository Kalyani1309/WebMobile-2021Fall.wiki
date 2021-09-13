# In-Class Programming - 3

## Description: 
Bootstrap's basics, especially the Grid Layout in Bootstrap, the fundamentals of RWD (Responsive Web Design), and some JavaScript.

## Introduction:
The purpose of this lesson is to utilize Bootstrap, specifically Grid Layout, to develop a responsive web page and JavaScript to create a dynamic web page. The first task is to develop a dynamic web page using JavaScript to build a Rock, Paper, Scissors game. The second task involves the development of a responsive web page with Bootstrap Grid Layout. 

**Task 1: Rock, Paper, Scissors**

The purpose of this task is to build a Rock, Paper, Scissors game through a dynamic web page using JavaScript.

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
[ICP-3 Video](https://youtu.be/qxWMKCGh0vI)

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
The first part of the Javascript is to declare and initialize the required variables, the choice of the user and ai choice. Each is initialized to 0 to test if a valid input has been entered.
```javascript
let ai_choice = 0,
    user_choice = 0;
```

Next, all of the following functions are contained within a function testing if the document is loaded.
```javascript
window.addEventListener('DOMContentLoaded', (event) => {
.
.
.
});
```

Then the document dividers for messages and buttons are retrieved and stored as variables for quick reference for later use. In addition, the first function which sets up the start page is called which contains rock, paper and scissors buttons which leads to a results page that contains a Play Again button which leads back to the start page.
```javascript
const messages = document.getElementById("rps_messages");
const buttons = document.getElementById("rps_buttons");

startScreen();
```
The start page contains a message instructing the user to select rock, paper or scissors and buttons for each option that lead to a results page. The first part is to clear all elements from the page. Then the button and message elements are created.
```javascript
let rock_button = document.createElement("BUTTON");
let paper_button = document.createElement("BUTTON");
let scissors_button = document.createElement("BUTTON");

rock_button.className = "TransparentButton";
rock_button.innerHTML = '<img src="Rock.png" width="67" height="68" alt="Rock">';
rock_button.onclick = function(){ determineResult("Rock"); };

paper_button.className = "TransparentButton";
paper_button.innerHTML = '<img src="Paper.png" width="67" height="68" alt="Paper">';
paper_button.onclick = function(){ determineResult("Paper"); };

scissors_button.className = "TransparentButton";
scissors_button.innerHTML = '<img src="Scissors.png" width="67" height="68" alt="Scissors">';
scissors_button.onclick = function(){ determineResult("Scissors"); };

let welcome_message = document.createElement("H1");
welcome_message.innerText = "Please select either Rock, Paper or Scissors";
```

The buttons required a transparent background with no border or outline to properly show the embed images.
```css
.TransparentButton {
    background-color: transparent;
    border: none;
    outline: none;
}
```
At this point, all of the required elements for the first page are done but they are not well organized. The next step was to add each element to column elements, then add the column elements to row elements then add the rows to either the messages divider or the buttons divider.
```javascript
let row1 = document.createElement("DIV");
...
row1.className = "row mt-2";
...

col1.appendChild(welcome_message);
col2.appendChild(rock_button);
col3.appendChild(paper_button);
col4.appendChild(scissors_button);

row1.appendChild(col1);
...

messages.appendChild(row1);
buttons.appendChild(row2);
```
The Start page looks like the following and leads to the results page when the user selects either rock, paper or scissors:

![1](https://github.com/Kalyani1309/WebMobile-2021Fall/blob/main/2021Fall-Web/Web_Lesson3/Documentation/1.JPG)

The next step was to determine the results of the match. The user selection is passed from the button and is used against a randomly selected option to determine either a tie, win or loss. The first step of this is to randomly select for the AI.
```javascript
const choices = ["Rock", "Paper", "Scissors"];
ai_choice = choices[Math.floor(Math.random() * 3)];
user_choice = user_selection;
```
Then the user selection is compared with the AI to determine a winner and call the results page function to setup the results page.
```javascript
if(user_choice === ai_choice) {
    endScreen("Tied");
}
else if(user_choice === "Rock") {
    if(ai_choice === "Scissors") {
        endScreen("Win");
    } else {
        endScreen("Lose");
    }
}
else if ...
```
The next function displays the results page. The first part of this is to clear the page, setup the elements and setup the responsive design just like the start page.
```javascript
messages.innerHTML = "";
buttons.innerHTML = "";

let result_message = document.createElement("H1");
result_message.innerText = "You " + result;

let user_message = document.createElement("H2");
user_message.innerText = "You selected:";

let ai_message = document.createElement("H2");
ai_message.innerText = "AI selected:";

let user_Img = document.createElement("IMG");
user_Img.src = user_choice + ".png";
user_Img.width = "67";
user_Img.height = "68";
user_Img.alt = user_choice;

let ai_Img = document.createElement("IMG");
ai_Img.src = ai_choice + ".png";
ai_Img.width = "67";
ai_Img.height = "68";
ai_Img.alt = ai_choice;

let reset_button = document.createElement("BUTTON");
reset_button.className = "btn btn-secondary";
reset_button.innerText = "Try Again";
reset_button.onclick = function(){ reset(); };

// Provide grid formatting
let row1 = document.createElement("DIV");
...
let col1 = document.createElement("DIV");
...

col1.appendChild(result_message);
col2.appendChild(user_message);
col2.appendChild(user_Img);
col3.appendChild(ai_message);
col3.appendChild(ai_Img);
col4.appendChild(reset_button);

row1.appendChild(col1);
...

messages.appendChild(row1);
messages.appendChild(row2);
buttons.appendChild(row3);
```
The last function resets the game.

```javascript
function reset() {
    console.log("Resetting game");
    running = true;
    ai_choice = 0;
    user_choice = 0;

    startScreen();
}
```
The results page looks like:

![2](https://github.com/Kalyani1309/WebMobile-2021Fall/blob/main/2021Fall-Web/Web_Lesson3/Documentation/2.JPG)


## Task 2: RWD (Responsive Web Design)

[HTML Source Code](https://github.com/Kalyani1309/WebMobile-2021Fall/blob/main/2021Fall-Web/Web_Lesson3/Source/Task2/input/input.html)

[CSS Source Code](https://github.com/Kalyani1309/WebMobile-2021Fall/blob/main/2021Fall-Web/Web_Lesson3/Source/Task2/css/style.css)

The first step was to import Bootstrap and link custom CSS style file:

```html
    <!-- Adding Bootstrap’s compiled CSS and JS to project.-->
    <link rel="stylesheet" href="https://stackpath.bootstrapcdn.com/bootstrap/4.3.1/css/bootstrap.min.css"
          integrity="sha384-ggOyR0iXCbMQv3Xipma34MD+dH/1fQ784/j6cY/iJTQUOhcWr7x9JvoRxT2MZw1T" crossorigin="anonymous">
    <script src="https://stackpath.bootstrapcdn.com/bootstrap/4.3.1/js/bootstrap.min.js"
            integrity="sha384-JjSmVgyd0p3pXB1rRibZUAYoIIy6OrQ6VrjIEaFf/nJGzIxFDsf4x0xIM+B07jRM" crossorigin="anonymous"></script>
    <!-- Custom CSS -->
    <link rel="stylesheet" type="text/css" href="../css/style.css">
```
Next, the contents of the body were placed into a Bootstrap container and divided into rows and columns:

```html
<body>
<div class="container">
    <div class="row">
        <div class="col-lg-4"> Content...
        </div>
    </div>
    .
    .
    .
</div>
</body>
```
Next the images were linked and made responsive by using the Bootstrap "img-fluid" class and also setting the width to 100% to fit to the width of the column:

```html
<img class="img-fluid" src="../SampleImages/image.png" width="100%">
```
Then the custom CSS text classes were added to the texts that needed the styling with texts needing a dark gray getting "drkGrayText" and light gray getting "ltgrayText" and the correct text alignment was added to each element.

```html
<h2 class="ltgrayText">Featured Work </h2>
...
<h3 class="drkGrayText text-center">TRAFFIC SIGN RECOGNITION</h3>
```
The respective CSS definitions were also created. Lato was determined to be the closest font of the hints that matched the mock-up. The Lato font family was imported from Google Fonts.

```css
@import url('https://fonts.googleapis.com/css?family=Lato');

.ltgrayText {
    font-family: Lato;
    color: #BCBBBB;
}

.drkGrayText {
     font-family: Lato;
     color: #666656;
}
```
Then a horizontal rule was added to the HTML and received styling reflecting the mock-up.

```css
hr {
    border-width:5px;
    margin-top: 0px;
}
```
Finally, personal information was added such as Name, position, and featured projects:

```html
<h1 class="drkGrayText text-right">KALYANI NIKURE</h1>
<h3 class="drkGrayText text-right">FRONT-END DEVELOPER</h3>
.
.
.
<h3 class="drkGrayText text-center">TRAFFIC SIGN RECOGNITION</h3>
<p class="text-center"><a class="drkGrayText" href="https://github.com/Kalyani1309/Traffic-Sign-Recognition">
    https://github.com/Kalyani1309/Traffic-Sign-Recognition</a></p>
```

The resulting web page appears as the following and is responsive to window resizing:

![3](https://github.com/Kalyani1309/WebMobile-2021Fall/blob/main/2021Fall-Web/Web_Lesson3/Documentation/3.JPG)

The screenshot which shows the webpage is responsive:

![4](https://github.com/Kalyani1309/WebMobile-2021Fall/blob/main/2021Fall-Web/Web_Lesson3/Documentation/4.JPG)