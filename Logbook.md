### In this file i will compile the daily goings-on for every day.

# Procesboek Week 1

## intro Week 1:

In the first week of functional programming i prioritized improving my rudimentary 
programming skills. I focused mostly on Arrays, Function, Objects and Data Structures.

I found that working with the data was still too complex for me so i went back to basics
by following the freecodecamp tutorials. I continued this on until thursday, where i started
working with the data again at the advice of my support group.

### Monday october 19th:

The first day of the course was mostly filled with lectures pertaining to the main task 
of this course. We were also told what we would do in the first two weeks, namely Functional
Programming. We were split up in support groups that have standups at the end of each day
and help eachother during the track. 

### Tuesday october 20th:

Today was filled once again with mostly lectures. At the start of the day, we were told   
what the deliverables were for this part of the course. After that the people that
weren't too familiar with programming, like myself, took a refreshing lecture on what we 
missed in the tech-track. After that we had lectures on using the terminal. I then
Continued working on my coding skill in freecodecamp. We finished of the day with a standup.
After that i followed a brief lecture by Robert on how to transform the .JSON file into a 
.JS file so we could use the data without a server. 

### Wednesday october 21st:

Today we started of with a live-coding session in which were thought the basics of cleaning
the data. I found this to be quite difficult, even though i eventually got the code to work,
I still struggle with making any meaningfull changes on my own. We then had a course on what
the teachers expect to see from our github repositories. Mostly concerning the contents of 
the Wiki.



    if (answers.length === 0) {
        console.error("Array must have items in it")
        return
        //geef answers een waarde
    }

    let answersforQuestion = []
    for (answer of answers) {
        answersforQuestion.push(answer[question])

    }

    return answersforQuestion //array van antwoorden voor een specifieke vraag.

_A part of the code from the lecture that is still don't fully understand_







### Thursday  october 22nd

Today i continued working in freecodeCamp primarily focusing on functions, objects & arrays.
I still find myself struggling with these aspects and i still don't fully understand how 
certain objects, parameters and variables communicate with eachother. In the day's standup,
i was advised to ask for more help and advise so starting tommorow i will just keep a call open
in our support group where i can communicate with the team more so i can start making some real 
progress with the task that was given.

### Friday october 23thrd

Friday i started up a call in our support group and i was helped by Max and Nino on the basics
of using filter. I was also helped by Victor on how to use functions. I made code that filter the 
answers relating to relatie.

```const surveyAnswers = data;

let kolomNaam = "relatie"

let lijstAntwoorden = getAnswersForQuestion(surveyAnswers, kolomNaam)

console.log("All survey answers are: ", lijstAntwoorden);
console.log("All filtered survey answers are: ", getFilteredAnswers());

//lijstAntwoorden = getAnswersForQuestion(surveyAnswers, [kolomNaam])

// returns all answers for a specific question in an array.
function getAnswersForQuestion(answers, question) {

    if (answers.length === 0) {
        console.error("Array must have items in it")
        return
        //geef answers een waarde
    }

    let answersforQuestion = []
    for (answer of answers) {
        answersforQuestion.push(answer[question])

    }

    return answersforQuestion //array van antwoorden voor een specifieke vraag.

}


//Filtert antwoorden op antwoorden die "Soms" of "Zeg ik liever niet bevatten (Geholpen door Max en Nino)
//Geholpen door victor met de function aan de praat krijgen


function getFilteredAnswers(results) {

    const result = lijstAntwoorden.filter(results => results.length < 4);

    return result;

}
```
_I made code capable of filtering out the relation data within the survey on data that is decisive.("ja" Or "Nee")_

![Results of my code](https://github.com/GosroPoorheydar/functional-programming/blob/main/Screenshot%20(429).png)

_Results of my code. The first result is before the filter and the second result is after._

### Monday October 26th

Today we started with a lecture on API's and how to use them. Then we held a brainstorm session in our support groups
with the purpose 

### Monday October 26th

Today we started with a lecture on API's and how to use them. Then we held a brainstorm session in our support groups
with the purpose 

## Hoofdvraag: Heeft de relatieve/hemelsbrede afstand tussen parkeergarages invloed op de individuele prijs van deze garages?

### Tuesday October 27th

We started out the day with a lecture on Impostor syndrome. Which is a mental state that makes you feel like you are
inferior skill wise to your peers. It's normal to feel like this, you just have to be aware of this and try to
not sell yourself short. We then continued with a live coding session where we focused

### Wednesday October 28th

### Thursday October 29th



### Friday October 30th