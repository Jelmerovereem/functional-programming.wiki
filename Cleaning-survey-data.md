### Introduction
In the first part of this _Information Design_ project the students filled in a survey with all sorts of questions. This survey generated a sheet with all the answers.
A classmate converted this into a .json file so we can easily work with this data with JavaScript. 🤗

### Cleaning the data
I've set up a small [NodeJS](https://nodejs.org/en/) server with [Express](https://www.npmjs.com/package/express).
After that I set up the necessary files:

![Project structure folder](https://user-images.githubusercontent.com/58043913/96995269-3b26a780-152e-11eb-9177-c93074478419.png)

There is this column that describes the eye color of the students. The data is in different formats; _#XXX, XXX, RGB(X,X,X), Blue_
So I have to format this data to one steady and consistent format.

First I get all the data and loop over it:

```js
data.forEach((student) => {
 console.log(student)
}

// output => {geboortedatum: "X", geboorteplaats: "X", hoeveelheidBroers: "X", hoeveelheidZussen: "X", hoeveelheidOomsEnTantes: "X", …} all the objects with the data of the students
```

Now I want to get all the eye colors.

```js
data.forEach((student) => {
 console.log(student.oogKleur);
}
```
Output:

![Eye colors output](https://user-images.githubusercontent.com/58043913/96996338-fdc31980-152f-11eb-904f-a734857b6086.png)

You see that there are different formats.
So then it was up to me to clean this data.

First replacing the dots and then removing spaces
```js
student.oogKleur = student.oogKleur.replace(".", ","); // remove all dots (for example: RGB(0.0.0) => RGB(0,0,0)) 
student.oogKleur = student.oogKleur.replace(" ", ""); // remove all unwanted spaces (for example: # xxx => #xxx)
```

After that I have to convert the, in Dutch, written colors to hex codes:
```js
student.oogKleur = student.oogKleur.toUpperCase(); // convert everything to uppercase for checks
if (student.oogKleur === "BRUIN") { // if bruin, convert to hex code brown
	student.oogKleur = "#8A7444";
} else if (student.oogKleur === "BLAUW") { //if blauw, convert to hex code blauw
	student.oogKleur = "#4266f5";
} else if (student.oogKleur === "LICHTBLAUW") { // ^^
	student.oogKleur = "#61d9fa";
} else if (student.oogKleur === "GROEN") { // ^^
	student.oogKleur = "#269600"
}
```
I could write this long if-else statement as a conditional (ternary) operator, but this is better for readability.

I saw color codes that were intended to be hex color codes, but didn't have the '#'.
```js
if (student.oogKleur[0] != "#" && student.oogKleur[0] != "R") { // if intend is a hex code but doesn't have # and if first letter isn't "R" for RGB(A)
	student.oogKleur = [student.oogKleur.slice(0, 0), "#", student.oogKleur.slice(0)].join(""); // first slice the data at the beginning and add the "#" to the first index place
}
```

***

And that's it for cleaning the eye colors! Now all the color codes are formatted correctly for the browser to read them.

![Correct formatted color codes](https://user-images.githubusercontent.com/58043913/96996949-12ec7800-1531-11eb-9855-7cb341948a6a.png)