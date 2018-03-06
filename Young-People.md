## About
Young people are the users of the system which attend challenges and claim rewards.

## Table of Contents
* [About](#about)
* [Properties](#properties)
* [API Calls](#api-calls)
  * [Find](#find)
  * [Edit](#edit)
  * [New](#new)
  * [Delete](#delete)
  * [Search](#search)

## Properties
Young People have the following properties:
```json
{
  "id": "56865432",
  "email": "tobysmith@hotmail.co.uk",
  "password": "sdgtuyji]kmjnhgfdserjhgfdsw32s5r54rrsesrytttfgofgtgoih",
  "firstName": "Toby",
  "surname": "Smith",
  "image": "img\/56865432.png",
  "skills": ["Arty", "Musical", "Creative"],
  "interests": ["Football", "Rugby", "Gaming"],
  "feedbacks": [
    {
      "rating": "5",
      "comment": "Great"
    },
    {
      "rating": "3",
      "comment": "Good"
    },
    {
      "rating": "1",
      "comment": "Bad"
    }
  ]
}	
```
> Note that passwords are hashed.

## API Calls

### Find
There are a few different ways to retrieve young people from the API, to retrieve specific young people a request can be sent containing their IDs using the keyword `find`.
```
/GetYoungPeople.php?find=3456
/GetYoungPeople.php?find=3456,7643,3564
```
Calls can also be made using the value `all`
```
/GetYoungPeople.php?find=all
```
Incorrect IDs will not throw errors and will just be ignored - if there are no young people at any of the given IDs then an empty array (`[]`) will be returned.

### Edit
To edit a pre-existing young person their ID must be given using the keyword `edit`. If the ID cannot be found the call will return `false`. All the properties to be edited are also then given in any order, for example, to edit the `firstName` and `surname` of a young person a call might look like this.
```
/GetYoungPeople.php?edit=3456&firstName=Adam&surname=Lee
```
The ID is the only property of a young person which cannot be edited. To edit array properties of young people all the wanted values must be given no-matter if they're being added or remaining. Array properties require square braces to be included with each value in the array.
```
/GetYoungPeople.php?edit=3456&skills[]=arty&skills[]=musical
```
If the edit is successful the call will return the edited young person object.

### New
To create a new young person there is not a specific keyword for the ID like `find` or `edit`. This is because the API itself generates the ID. To create a young person a call just needs to contain the properties to set, any unset properties will be null. If the creation is successful the call will return the newly created young person object.
```
/GetYoungPeople.php?firstName=Adam&surname=Lee&skills[]=Arty&skills[]=Musical
```
The above call creates the following challenge
```json
{
  "id": "5637932",
  "email": null,
  "password": null,
  "firstName": "Adam",
  "surname": "Lee",
  "image": null,
  "skills": ["Arty", "Musical"],
  "interests": [
    ],
  "feedbacks": [
    ]
}	
```

### Delete
To delete a young person its ID needs to be given with the `delete` keyword. If the ID cannot be found then the call will return `false`. If successful, the call will return the now deleted young person object.
```
/GetYoungPeople.php?delete=3456
```

### Search
To find a young person without giving its ID a call can be made to query the young people and return all relevant results. A query needs to be at least two characters long to match with any young people. The query is given with the `search` keyword. Searches are not case-sensitive and all given results are ordered by relevancy with the most relevant first. Young people can match the query with their `firstName`, `surname`, `skills`, and `interests`.
```
/GetYoungPeople.php?search=Devon
```
Search results can be refined by including values which the young people much match exactly. Exact values are given with the keyword `where` and user a CSS-like syntax where properties are separated from their values with colons and different properties are separated by semi-colons.
```
/GetYoungPeople.php?search=Devon&where=reward:500;name:ExampleName
```
Calls cannot contain empty exact value properties or value as this will return a parsing error, calls also cannot have trailing colons or semi-colons.