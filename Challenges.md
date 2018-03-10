## About
Challenges are what the challengers create, admins approve, and young people attend.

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
Challenges have the following properties:
```json
{  
    "id":"6718225834",
    "challenger":56789,
    "adminApproved":false,
    "name":"Devon Life Article",
    "image":"Data/UserPhotos/6718225834.png",
    "skills":[  
        "Arty",
        "Musical"
    ],
    "description":"Hey! We would like you to...",
    "reward":500,
    "location1":"Something Street",
    "location2":"Something City",
    "location3":"Postcode",
    "closingTime":"2018-02-28T18:25:43.000Z",
    "minAttendees":5,
    "maxAttendees":10,
    "attendees":[  
        "6718225583",
        "6718227825"
    ]
}
```

## API Calls

### New
To create a challenge a call just needs to contain the properties to set, any unset properties will be `null`. If the creation is successful the call will return the newly created challenge object.
```
/GetChallenges.php?name=Devon Life Article&description=Hey! We want...&skills[]=Arty&skills[]=Musical
```
The above call creates the following challenge
```json
{  
    "id":"6718225834",
    "challenger":null,
    "adminApproved":false,
    "name":"Devon Life Article",
    "image":"Data/UserPhotos/6718225834.png",
    "skills":[  
        "Arty",
        "Musical"
    ],
    "description":"Hey! We want...",
    "reward":null,
    "location1":null,
    "location2":null,
    "location3":null,
    "closingTime":null,
    "minAttendees":null,
    "maxAttendees":null,
    "attendees":[
    ]
}
```

### Edit
To edit a pre-existing challenge its `ID` must be given using the keyword `edit`. If the `ID` cannot be found the call will return `false`. All the properties to be edited are also then given in any order, for example, to edit the `name` and `description` of a challenge a call might look like this.
```
/GetChallenges.php?edit=6718225834&name=New Name&description=New Description
```
The ID and image are the only property of a challenge which cannot be edited. To edit array properties of challenges all the wanted values must be given no-matter if they're being added or remaining. Array properties require square braces to be included with each value in the array.
```
/GetChallenges.php?edit=6718225834&skills[]=arty&skills[]=musical
```
If the edit is successful the call will return the edited challenge object.

### Push
The array properties of challenges can also have elements push to them with the `push` keyword. Multiple values can be pushed at once and multiple array properties can be pushed to at once. Pushing does not allow duplicate values and will also strip duplicates out of the existing array.
```
/GetChallenges.php?push=6718225834&skills[]=Arty&skills[]=Musical
```

### Pop
The array properties of challenges can also have elements popped from them with the `pop` keyword. Multiple values can be popped at once and multiple array properties can be popped from at once. Popping does not allow duplicate values and will also strip duplicates out of the existing array.
```
/GetChallenges.php?push=6718225834&skills[]=Arty&skills[]=Musical
```

### Delete
To delete specific challenges, their `ID`s need to be given with the `delete` keyword. If no matching `ID`s can be found then the call will return an empty array (`[]`). If successful, the call will return the now deleted young person objects.
```
/GetChallenges.php?delete=6718225834
/GetChallenges.php?delete=6718225834,6718225736,6718225985
```

### Find
There are a few different ways to retrieve challenges from the API, to retrieve specific challenges a request can be sent containing their IDs using the keyword `find`.
```
/GetChallenges.php?find=6718225834
/GetChallenges.php?find=6718225834,6718226793,6718227326
```
Calls can also be made using the value `all`
```
/GetChallenges.php?find=all
```
Incorrect `ID`s will not throw errors and will just be ignored - if there are no challenges at any of the given `ID`s then an empty array (`[]`) will be returned.

### Search
To find a challenge without giving its `ID` a call can be made to query the challenges and return all relevant results. A query needs to be at least two characters long to match with any challenges. The query is given with the `search` keyword. Searches are not case-sensitive and all given results are ordered by relevancy with the most relevant first. Challenges can match the query with their `name`, `description`, `skills`, and `location`.
```
/GetChallenges.php?search=Devon
```
Search results can be refined by including values which the challenges much match exactly. Exact values are given with the keyword `where` and user a CSS-like syntax where properties are separated from their values with colons and different properties are separated by semi-colons.
```
/GetChallenges.php?search=Devon&where=reward:500;name:Devon Life Article
```
Calls cannot contain empty exact value properties or value as this will return a parsing error, calls also cannot have trailing colons or semi-colons.