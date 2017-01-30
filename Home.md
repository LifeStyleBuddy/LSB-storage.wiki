Welcome to the LSB-storage wiki!

# Storage Service

Storage service is responsible for handling all data related requests. Mainly, this service include persistence and retrieval related tasks. The storage service layer sits on top of databases in order to provide data to all other modules in the application. This module can talk to Local Database Service (SQLite DB) and to external API adapter (PIXABAY API and EDAMAM API).

## Endpoints

### **GET/storage/getPicture**

https://aqueous-thicket-19730.herokuapp.com/introsde/storage/getPicture

**Description**

Gets a link from pixabay with a random image+quote. Tag: "frasi+citazioni", "jogging"

**Content type**

APPLICATION_JSON

**Response example**

`{"picture_url":"https://pixabay.com/get/e13db90f29f21c2ad65a5854e7454595e472e2c818b5194492f4c079a3e4_640.jpg"}`




### **GET/storage/getLunchRecipe**

https://aqueous-thicket-19730.herokuapp.com/introsde/storage/getLunchRecipe

**Description**

Gets a random recipe with all the info (ingredients, image, title of plats) from EDAMAM API. Research key used: "q=Pasta", "diet=balanced"

**Content type**

APPLICATION_JSON

**Response example**

`{"ingredients":"1 head broccoli , about 300g, cut into small florets; 5 tbsp pesto; 8 rashers smoked bacon , cut into large pieces; 500.0g pack shaped pasta (we used farfalle); Grated parmesan , to serve; ","image":"https://www.edamam.com/web-img/b67/b67aa80e57fffe2bdfefede6835ac159.jpg","label":"Bacon & Broccoli Pasta","url":"http://www.bbcgoodfood.com/recipes/2017/bacon-and-broccoli-pasta"}`




### **GET/storage/getDinnerRecipe**

https://aqueous-thicket-19730.herokuapp.com/introsde/storage/getDinnerRecipe

**Description**

Gets a random recipe with all the info (ingredients, image, title of plats) from EDAMAM API. Research key used: "diet=low-carb"

**Content type**

APPLICATION_JSON

**Response example**

`{"ingredients":"1/2 lb aged manchego; Tomato sauce; 2 tablespoons olive oil; 1/2 cup piquillo pepper, sliced; 2 vidalia onions, finally sliced; 1/2 lb spanish chorizo; ","image":"https://www.edamam.com/web-img/323/32319a354b0dfd5f82085adb79ebc533.jpg","label":"Pizza with Chorizo, Piquillo Peppers, Caramelized Sweet Onions & Aged Manchego","url":"http://www.zencancook.com/2010/07/pizza-with-chorizo-piquillo-peppers-caramelized-sweet-onions-aged-manchego/"}`




### **GET/storage/getPersonInfo/{personId}**

https://aqueous-thicket-19730.herokuapp.com/introsde/storage/getPersonInfo/1

**Description**

Gets the personal information about the user with id = {personId}. + "currentHealth" that shows the list of measure for the user + "currentGoal" that shows the list of goal already set for the user

**Content type**

APPLICATION_JSON

**Response example**

`{"birthdate":"06/08/1993 10:00:00","currentGoal":{"goal":[{"date":"03/01/2017 11:00:00","idGoal":4,"type":"steps","value":"7000","valueType":"double"},{"date":"09/08/2016 10:00:00","idGoal":2,"type":"cal","value":"1400","valueType":"double"}]},"currentHealth":{"measure":[{"date":"09/08/2016 10:00:00","idMeasure":1,"type":"weight","value":"90","valueType":"double"},{"date":"03/01/2017 11:00:00","idMeasure":3559,"type":"height","value":"174","valueType":"integer"}]},"email":"alessio.spallino@gmail.com","idPerson":1,"lastname":"SpallinoFFFFFFFFF","name":"Alessio"}`




### **POST/storage/newMeasure/{personId}**

https://aqueous-thicket-19730.herokuapp.com/introsde/storage/newMeasure/{personId}

**Description**

This method give the possibility to create a new measure.
Input: json object

**Content type**

APPLICATION_JSON

**Input example**

`{`
	`"type":"weight",`
	`"value":"59",`
	`"valueType":"double"`
`}`

**Response example**

`{`
  `"date": "30/01/2017 02:10:32",`
  `"idMeasure": 3608,`
  `"type": "weight",`
  `"value": "59",`
  `"valueType": "double"`
`}`




### **POST/storage/newGoal/{personId}**

https://aqueous-thicket-19730.herokuapp.com/introsde/storage/newGoal/{personId}

**Description**

This method give the possibility to create a new goal for a specific user ( {personId} ).
Input: json object

**Content type**

APPLICATION_JSON

**Input example**

`{`
	`"type":"steps",`
	`"value":"5900",`
	`"valueType":"double"`
`}`

**Response example**

`{`
  `"date": "30/01/2017 02:10:32",`
  `"idMeasure": 3608,`
  `"type": "steps",`
  `"value": "5900",`
  `"valueType": "double"`
`}`