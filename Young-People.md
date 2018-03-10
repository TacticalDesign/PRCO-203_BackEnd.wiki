## About
Young people are the users of the system which attend challenges and claim rewards.

## Table of Contents
* [About](#about)
* [Properties](#properties)
* [API Calls](#api-calls)
  * [New](#new)
  * [Edit](#edit)
  * [Push](#push)
  * [Pop](#pop)
  * [Delete](#delete)
  * [Find](#find)
  * [Search](#search)

## Properties
Young People have the following properties:
```json
{
  "id": "6718232100",
  "email": "tobysmith@hotmail.co.uk",
  "password": "$2y$10$Z4jemAwU1Q4WBeBf7nH0r.iM8P4a2MKV8.5aXzmflaMlZ.aCm41B.",
  "firstName": "Toby",
  "surname": "Smith",
  "image": "Data/UserPhotos/6718232100.png",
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

### New
To create a new young person there is not a specific keyword for the `ID` like `find` or `edit`. This is because the API itself generates the `ID`. To create a young person a call just needs to contain the properties to set, any unset properties will be `null`. If the creation is successful the call will return the newly created young person object.
```
/GetYoungPeople.php?firstName=Toby&surname=Smith&skills[]=Arty&skills[]=Musical
```
The above call creates the following young person
```json
{  
    "id":"6718232100",
    "email":null,
    "password":null,
    "firstName":"Toby",
    "surname":"Smith",
    "image":"Data/UserPhotos/6718232100.png",
    "skills":[
        "Arty",
        "Musical"
    ],
    "interests":[
    ],
    "feedbacks":[
    ]
}
```

### Edit
To edit a pre-existing young person their `ID` must be given using the keyword `edit`. If the `ID` cannot be found the call will return `false`. All the properties to be edited are also then given in any order, for example, to edit the `firstName` and `surname` of a young person a call might look like this.
```
/GetYoungPeople.php?edit=6718232100&firstName=Toby&surname=Smith
```
The `ID` and `image` are the only properties of a young person which cannot be edited. To edit array properties of young people all the wanted values must be given no-matter if they're being added or remaining. Array properties require square braces to be included with each value in the array.
```
/GetYoungPeople.php?edit=6718232100&skills[]=Arty&skills[]=Musical
```
If the edit is successful the call will return the edited young person object.

### Push
The array properties of young people can also have elements push to them with the `push` keyword. Multiple values can be pushed at once and multiple array properties can be pushed to at once. Pushing does not allow duplicate values and will also strip duplicates out of the existing array.
```
/GetChallengers.php?push=6718232100&skills[]=Arty&skills[]=Musical
```

### Pop
The array properties of young people can also have elements popped from them with the `pop` keyword. Multiple values can be popped at once and multiple array properties can be popped from at once. Popping does not allow duplicate values and will also strip duplicates out of the existing array.
```
/GetChallengers.php?pop=6718232100&skills[]=Arty&skills[]=Musical
```

### Delete
To delete specific young people, their `ID`s need to be given with the `delete` keyword. If no matching `ID`s can be found then the call will return an empty array (`[]`). If successful, the call will return the now deleted young person objects.
```
/GetYoungPeople.php?delete=6718232100
/GetYoungPeople.php?delete=6718232100,6718232568,6718238935
```

### Find
There are a few different ways to retrieve young people from the API, to retrieve specific young people a request can be sent containing their IDs using the keyword `find`.
```
/GetYoungPeople.php?find=6718232100
/GetYoungPeople.php?find=6718232100,6718236735,6718238937
```
Calls can also be made using the value `all`
```
/GetYoungPeople.php?find=all
```
Incorrect `ID`s will not throw errors and will just be ignored - if there are no young people at any of the given `ID`s then an empty array (`[]`) will be returned.

### Search
To find a young person without giving its `ID` a call can be made to query the young people and return all relevant results. A query needs to be at least two characters long to match with any young people. The query is given with the `search` keyword. Searches are not case-sensitive and all given results are ordered by relevancy with the most relevant first. Young people can match the query with their `firstName`, `surname`, `skills`, and `interests`.
```
/GetYoungPeople.php?search=Tob
```
Search results can be refined by including values which the young people much match exactly. Exact values are given with the keyword `where` and user a CSS-like syntax where properties are separated from their values with colons and different properties are separated by semi-colons.
```
/GetYoungPeople.php?search=Music&where=firstName:Toby;surname:Smith
```
Calls cannot contain empty exact value properties or value as this will return a parsing error, calls also cannot have trailing colons or semi-colons.