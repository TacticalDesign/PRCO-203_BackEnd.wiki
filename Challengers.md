## About
Challengers are the companies which set challenges for the Admins to approve and the Young People to complete.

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
Challengers have the following properties:
```json
{
    "id" : "34567878",
    "email" : "dave@devonlife.com",
    "password" : "sw34567878ikjhgfde456789oiuytrewsdcdfghjkjhgfd",
    "name" : "Devon Life",
    "image" : "img\/34567878.png",
    "cover" : "img\/cover\/34567878.png",
    "colour" : "#958374",
    "contactEmail" : "contact@devonlife.com",
    "contactPhone" : "07562354851",
    "about" : "This is about our company",
    "currentChallenges" : ["2345678", "876543"],
    "archivedChallenges" : []
}	
```
> Note that passwords are hashed.

## API Calls

### Find
There are a few different ways to retrieve challengers from the API, to retrieve specific challengers a request can be sent containing their IDs using the keyword `find`.
```
/GetChallengers.php?find=34567878
/GetChallengers.php?find=34567878,348478,345578
```
Calls can also be made using the value `all`
```
/GetChallengers.php?find=all
```
Incorrect IDs will not throw errors and will just be ignored - if there are no challengers at any of the given IDs then an empty array (`[]`) will be returned.

### Edit
To edit a pre-existing challenger their ID must be given using the keyword `edit`. If the ID cannot be found the call will return `false`. All the properties to be edited are also then given in any order, for example, to edit the `name` of a challenger a call might look like this.
```
/GetChallengers.php?edit=34567878&name=Devon Life
```
The ID is the only property of a challenger which cannot be edited. To edit array properties of challengers all the wanted values must be given no-matter if they're being added or remaining. Array properties require square braces to be included with each value in the array.
```
/GetChallengers.php?edit=34567878&currentChallenges[]=2345678&currentChallenges[]=876543
```
If the edit is successful the call will return the edited challenger object.

### New
To create a new challenger there is not a specific keyword for the ID like `find` or `edit`. This is because the API itself generates the ID. To create a challenger a call just needs to contain the properties to set, any unset properties will be null. If the creation is successful the call will return the newly created challenger object.
```
/GetChallengers.php?name=Devon Life&email=dave@devonlife.com&currentChallenges[]=2345678&currentChallenges[]=876543
```
The above call creates the following challenge
```json
{
    "id" : "34567878",
    "email" : "dave@devonlife.com",
    "password" : null,
    "name" : "Devon Life",
    "image" : null,
    "cover" : null,
    "colour" : null,
    "contactEmail" : null,
    "contactPhone" : null,
    "about" : null,
    "currentChallenges" : ["2345678", "876543"],
    "archivedChallenges" : []
}	
```

### Delete
To delete a challenger its ID needs to be given with the `delete` keyword. If the ID cannot be found then the call will return `false`. If successful, the call will return the now deleted challenger object.
```
/GetChallengers.php?delete=345678
```

### Search
To find a challenger without giving its ID a call can be made to query the challengers and return all relevant results. A query needs to be at least two characters long to match with any challengers. The query is given with the `search` keyword. Searches are not case-sensitive and all given results are ordered by relevancy with the most relevant first. Challengers can match the query with their `name` and `about`.
```
/GetChallengers.php?search=Devon
```
Search results can be refined by including values which the challengers much match exactly. Exact values are given with the keyword `where` and user a CSS-like syntax where properties are separated from their values with colons and different properties are separated by semi-colons.
```
/GetChallengers.php?search=Devon&email=contact@devonlife.com&name=Devon Life
```
Calls cannot contain empty exact value properties or value as this will return a parsing error, calls also cannot have trailing colons or semi-colons.