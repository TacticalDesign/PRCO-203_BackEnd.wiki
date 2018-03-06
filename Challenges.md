## About
Challenges are what the challengers create, admins approve, and young people attend.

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
Challenges have the following properties:
```json
{
  "id": "23456789",
  "challenger": 56789,
  "adminApproved": false,
  "name": "New Name",
  "image": "img\/23456789.png",
  "skills": ["Arty", "Musical"],
  "description": "New Description",
  "reward": 500,
  "location1": "Something Street",
  "location2": "Something City",
  "location3": "Postcode",
  "closingTime": "2018-02-28T18:25:43.000Z",
  "minAttendees": 5,
  "maxAttendees": 10,
  "attendees": ["4563", "7585"]
}
```

## API Calls

### Find
There are a few different ways to retrieve challenges from the API, to retrieve specific challenges a request can be sent containing their IDs using the keyword `find`.
```
/GetChallenges.php?find=3456
/GetChallenges.php?find=3456,7643,3564
```
Calls can also be made using the value `all`
```
/GetChallenges.php?find=all
```
Incorrect IDs will not throw errors and will just be ignored - if there are no challenges at any of the given IDs then an empty array (`[]`) will be returned.

### Edit
To edit a pre-existing challenge its ID must be given using the keyword `edit`. If the ID cannot be found the call will return `false`. All the properties to be edited are also then given in any order, for example, to edit the `name` and `description` of a challenge a call might look like this.
```
/GetChallenges.php?edit=3456&name=New Name&description=New Description
```
The ID is the only property of a challenge which cannot be edited. To edit array properties of challenges all the wanted values must be given no-matter if they're being added or remaining. Array properties require square braces to be included with each value in the array.
```
/GetChallenges.php?edit=3456&skills[]=arty&skills[]=musical
```
If the edit is successful the call will return the edited challenge object.

### New
To create a new challenge there is not a specific keyword for the ID like `find` or `edit`. This is because the API itself generates the ID. To create a challenge a call just needs to contain the properties to set, any unset properties will be null. IF the creation is successful the call will return the newly created challenge object.
```
/GetChallenges.php?name=New Name&description=New Description&skills[]=Arty&skills[]=Musical
```
The above call creates the following challenge
```json
{
  "id": "23456789",
  "challenger": null,
  "adminApproved": false,
  "name": "New Name",
  "image": null,
  "skills": ["Arty", "Musical"],
  "description": "New Description",
  "reward": null,
  "location1": null,
  "location2": null,
  "location3": null,
  "closingTime": null,
  "minAttendees":null,
  "maxAttendees":null,
  "attendees": []
}
```

### Delete
To delete a challenge its ID needs to be given with the `delete` keyword. If the ID cannot be found then the call will return `false`. If successful, the call will return the now deleted challenge object.
```
/GetChallenges.php?delete=3456
```

### Search
To find a challenge without giving its ID a call can be made to query the challenges and return all relevant results. A query needs to be at least two characters long to match with any challenges. The query is given with the `search` keyword. Searches are not case-sensitive and all given results are ordered by relevancy with the most relevant first. Challenges can match the query with their `name`, `description`, `skills`, and `location`.
```
/GetChallenges.php?search=Devon
```
Search results can be refined by including values which the challenges much match exactly. Exact values are given with the keyword `where` and user a CSS-like syntax where properties are separated from their values with colons and different properties are separated by semi-colons.
```
/GetChallenges.php?search=Devon&where=reward:500;name:ExampleName
```
Calls cannot contain empty exact value properties or value as this will return a parsing error, calls also cannot have trailing colons or semi-colons.