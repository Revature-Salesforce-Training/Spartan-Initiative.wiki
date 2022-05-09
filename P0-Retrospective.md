# Project 0
***
## Team Review
* What went well: Assisting others with JS when issues arose, practice presenting to team more
* How to continue that success: Continue our excellent communication through out the team.
* What didn't go well: try catch blocks, JavaScript.
* How to improve: practice presenting to team more. Improve website esthetics, research and question instructor. 

### Trenton
* What went well: Connecting API, general layout and design, my understanding of the new JS I learned
* How to continue that success: MORE n MORE CSS, learn more JS items for even more dynamic features
* What didn't go well: layout of tables
* How to improve:ask for more feedback from team, write down ALL recommendations from trainer as they are given
![codesnip](https://user-images.githubusercontent.com/61704978/166948042-b30aa502-c551-4a03-b559-8ab89fe921c4.png)


### Matt
* What went well: The responsive design and dynamic loading of content.
* How to continue that success: Keep practicing building websites.
* What didn't go well: trouble shooting
* How to improve: getting comfortable with the browser development tools
```
// Fetch list of upcoming contests
async function getKontests () {
    resultsBody.innerHTML = '';
    table.style.display = 'block';
    let results = await fetch(`https://kontests.net/api/v1/all`);
    let kontests = await results.json();
    for (let box of boxes) {
        if (box.checked) {
            for (let element of kontests) {
                let pattern = /NULL/;
                if (element.status == 'BEFORE' && !pattern.test(element.name) && box.value == element.site) {
                    rowAdder(element);
```

### Louis
* What went well: The HTML, CSS and JavaScript that has not only been learned but has accelerated my learning process 
* How to continue that success: continue learning new subjects and PRACTICE the code and parts needed as well to cement  subjects.
* code I am proud of 

//generate a random number for API to referance a random point
let rando = Math.floor(Math.random() * (99 - 0) + 0);


* What didn't go well: the CSS and API connectors were more challenging than expected.
* How to improve: More time to code to put in practice the material learned instead of simple memorization.

### Noah
* What went well: HTML & Javascript Code, Figuring out API calls
* How to continue that success: Continuing to tinker with HTML/CSS/JS and refine any weak areas. Reinforce my strengths
* What didn't go well: API calls took hours upon hours to figure out, cutting into project time. CSS styling was not the best. Try/catch block was not successful
* How to improve: Spend more time studying all web dev subjects, figure out how to smoothly integrate HTML/CSS/Js

### Samir
* What went well: CSS Styling, HTML Code, Implementing an API with JavaScript.
* How to continue that success: Continue to study and practice what we learn in training.
* What didn't go well: implementing an extra function that gives the info of 
* How to improve: Continue to focus my time on the work and to continue to study and learn.
![p0 code](https://user-images.githubusercontent.com/103462137/167474969-a4a7a0dd-b606-4d6a-9269-fb4a54cace9f.PNG)

