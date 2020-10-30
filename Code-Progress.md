## Surveydat code.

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

```
// Shows all unique values in an arry (Applicable to all data).

function findUniqueValues(valueArray) {
    let uniqueArray = []
    valueArray.map(item => {
        if (uniqueArray.indexOf(item) == -1) {
            uniqueArray.push(item)
        }
    })
    return uniqueArray
}

```
_I added code to this project to find all unique values in a data column._

## RDW data code


