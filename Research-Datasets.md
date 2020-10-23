For this assignment, I had to examine/research the [datasets](https://opendata.rdw.nl/browse?category=Parkeren&provenance=official) from the RDW(Netherlands Vehicle Authority).

After browsing through the 37 dataset's descriptions I choose to dive deeper into the [_Open Data Parkeren: GEBIED_](https://opendata.rdw.nl/Parkeren/Open-Data-Parkeren-GEBIED/adw6-9hsg) dataset.

This dataset presents the different types of parking facilities. Like parking garages, paid spots, parking with a permit, etc.

First I opened this dataset into a visualizer:

[[images/visualisation_dropdown.jpg]]

It opened the dataset directly into Plot.ly:

[[images/opened_plotly.jpg]]

I traced the data using a pie chart and using the _UsageId_ for the types of parking facilities.
This pie chart rose up:

![Pie Chart](https://user-images.githubusercontent.com/58043913/96457222-c860b800-121f-11eb-9b2c-47d9a2cb7d43.png)
You can see that 46.9% of all parking facilities are paid spots.

### Evaluation

First I really didn't know where to look, the data didn't make sense on its own, just like the column variables.
But after I read the dataset description and the "Columns in this Dataset" section I understood more of this dataset. Now I could make sense out of it.

![](https://user-images.githubusercontent.com/58043913/96497671-5605cd00-124b-11eb-9549-bdd2dd41b897.png)

For this simple and quick look into the datasets of the RDW I am happy that I am beginning to understand how these datasets work.

## Fetching RDW data with API
I read the [documentation](https://dev.socrata.com/foundry/opendata.rdw.nl/adw6-9hsg) on working with this API first.
It said I first had to sign up for an app token, so I did. (Like a good dog 🐶)
After I created an account and generated an app token I went back to the documentation.
You have 2 options to fetch the data:
1. Using an options object
2. Just paste the options like queries into the URL

For simplicity, I chose option 2.
I already know the concepts of the [.fetch() native API](https://developer.mozilla.org/en-US/docs/Web/API/Fetch_API).

So I wrote a simple snippet for fetching this data:

```js
fetch('https://opendata.rdw.nl/resource/adw6-9hsg.json?$$app_token=MYAPPTOKENHANDSOFF') // fetch the dataset
.then(response => response.json()) // parse it to .json()
.then((data) => {
	console.log(data); // log the array of data
	data.forEach((dataObject) => { // loop through this array
		document.querySelector("body").insertAdjacentHTML("afterbegin", `<span>${dataObject.usageid}</span>`); // insert data into HTML
	})
});
```
Output:
![Output of RDW data](https://user-images.githubusercontent.com/58043913/97000567-2dc1eb00-1537-11eb-982c-cc6c60b4851e.png)

Yeeyy, it works!🎉 (duh..)

### Evaluation
I've worked with the `.fetch()` API before, so this was not new to me. But it's good I investigated this API.
I think the API is very easy to work with, with 3 lines of code you have received the basic data.