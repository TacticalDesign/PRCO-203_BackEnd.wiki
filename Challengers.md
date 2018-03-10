## About
Challengers are the companies which set challenges for the Admins to approve and the Young People to complete.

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
Challengers have the following properties:
```json
{  
    "id":"6718214456",
    "email":"dave@devonlife.com",
    "password":"$2y$10$VHxfmjVPsZlbd4j1mmfwLuFls2VwjOF8NK6TdLCIcE\/jqGbws1dNC",
    "name":"Devon Life",
    "image":"Data\/UserPhotos\/6718214456.png",
    "cover":"Data\/CoverPhotos\/6718214456.png",
    "colour":"585638",
    "contactEmail":"contact@devonlife.com",
    "contactPhone":"07867365427",
    "about":"This is about Devon Life",
    "currentChallenges":[
    ],
    "archivedChallenges":[
    ]
}
```
> Note that passwords are hashed.

## API Calls

### New
To create a challenger a call just needs to contain the properties to set, any unset properties will be null. If the creation is successful the call will return the newly created challenger object.
```
/GetChallengers.php?name=Devon Life&email=dave@devonlife.com&currentChallenges[]=2345678&currentChallenges[]=876543
```
The above call creates the following challenger
```json
{  
    "id":"6718214456",
    "email":"dave@devonlife.com",
    "password":null,
    "name":"Devon Life",
    "image":null,
    "cover":null,
    "colour":null,
    "contactEmail":null,
    "contactPhone":null,
    "about":null,
    "currentChallenges":[  
        "2345678",
        "876543"
    ],
    "archivedChallenges":[
    ]
}
```

### Edit
To edit a pre-existing challenger their `ID` must be given using the keyword `edit`. If the `ID` cannot be found the call will return `false`. All the properties to be edited are also then given in any order, for example, to edit the `name` of a challenger a call might look like this.
```
/GetChallengers.php?edit=6718214456&name=Devon Life
```
The `ID`, `image`, and `cover` are the only properties of a challenger which cannot be edited. To edit array properties of challengers all the wanted values must be given no-matter if they're being added or remaining. Array properties require square braces to be included with each value in the array.
```
/GetChallengers.php?edit=6718214456&currentChallenges[]=2345678&currentChallenges[]=876543
```
If the edit is successful the call will return the edited challenger object.

### Push
The array properties of Challengers can also have elements push to them with the `push` keyword. Multiple values can be pushed at once and multiple array properties can be pushed to at once. Pushing does not allow duplicate values and will also strip duplicates out of the existing array.
```
/GetChallengers.php?push=6718214456&currentChallenges[]=2345678&currentChallenges[]=876543
```

### Pop
The array properties of Challengers can also have elements popped from them with the `pop` keyword. Multiple values can be popped at once and multiple array properties can be popped from at once. Popping does not allow duplicate values and will also strip duplicates out of the existing array.
```
/GetChallengers.php?pop=6718214456&currentChallenges[]=2345678&currentChallenges[]=876543
```

### Delete
To delete specific challengers, their `ID`s need to be given with the `delete` keyword. If no matching `ID`s can be found then the call will return an empty array (`[]`). If successful, the call will return the now deleted young person objects.
```
/GetChallengers.php?delete=6718214456
/GetChallengers.php?delete=6718214456,6718214427,6718214591
```

### Find
There are a few different ways to retrieve challengers from the API, to retrieve specific challengers a request can be sent containing their `ID`s using the keyword `find`.
```
/GetChallengers.php?find=6718214456
/GetChallengers.php?find=6718214456,6718214738,6718214958
```
Calls can also be made using the value `all`
```
/GetChallengers.php?find=all
```
Incorrect `ID`s will not throw errors and will just be ignored - if there are no challengers at any of the given `ID`s then an empty array (`[]`) will be returned.

### Search
To find a challenger without giving its `ID` a call can be made to query the challengers and return all relevant results. A query needs to be at least two characters long to match with any challengers. The query is given with the `search` keyword. Searches are not case-sensitive and all given results are ordered by relevancy with the most relevant first. Challengers can match the query with their `name` and `about`.
```
/GetChallengers.php?search=Devon
```
Search results can be refined by including values which the challengers much match exactly. Exact values are given with the keyword `where` and user a CSS-like syntax where properties are separated from their values with colons and different properties are separated by semi-colons.
```
/GetChallengers.php?search=Devon&where=email:contact@devonlife.com;name:Devon Life
```
Calls cannot contain empty exact value properties or value as this will return a parsing error, calls also cannot have trailing colons or semi-colons.