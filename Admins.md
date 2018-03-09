## About
Admins are the moderators of the Challengers challenges and the Young People's profiles.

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
Admins have the following properties:
```json
{  
    "id":"6618014531",
    "email":"tobysmith568@hotmail.co.uk",
    "password":"234yujhgfder5678ijhgfr5678ikjhgdtgrhreh",
    "firstName":"Toby",
    "surname":"Smith",
    "image":"Data\/Photos/\6618014531.png"
}
```
> Note that passwords are hashed.

## API Calls

### Find
There are a few different ways to retrieve Admins from the API, to retrieve specific Admins a request can be sent containing their IDs using the keyword `find`.
```
/GetAdmins.php?find=34567878
/GetAdmins.php?find=34567878,348478,345578
```
Calls can also be made using the value `all`
```
/GetAdmins.php?find=all
```
Incorrect IDs will not throw errors and will just be ignored - if there are no Admins at any of the given IDs then an empty array (`[]`) will be returned.

### Edit
To edit a pre-existing Admin their ID must be given using the keyword `edit`. If the ID cannot be found the call will return `false`. All the properties to be edited are also then given in any order, for example, to edit the `firstName` of a Admin a call might look like this.
```
/GetAdmins.php?edit=6618014531&firstName=Toby
```
The ID is the only property of a Admin which cannot be edited. If the edit is successful the call will return the edited Admin object.

### New
To create a new Admin there is not a specific keyword for the ID like `find` or `edit`. This is because the API itself generates the ID. To create a Admin a call just needs to contain the properties to set, any unset properties will be null. If the creation is successful the call will return the newly created Admin object.
```
/GetAdmins.php?firstName=Toby&surname=Smith&email=tobysmith568@gmail.com
```
The above call creates the following challenge
```json
{  
    "id":"6618014531",
    "email":"tobysmith568@hotmail.co.uk",
    "password":null,
    "firstName":"Toby",
    "surname":"Smith",
    "image":"Data\/Photos/\6618014531.png"
}	
```

### Delete
To delete a Admin its ID needs to be given with the `delete` keyword. If the ID cannot be found then the call will return `false`. If successful, the call will return the now deleted Admin object.
```
/GetAdmins.php?delete=345678
```

### Search
To find a Admin without giving its ID a call can be made to query the Admins and return all relevant results. A query needs to be at least two characters long to match with any Admins. The query is given with the `search` keyword. Searches are not case-sensitive and all given results are ordered by relevancy with the most relevant first. Admins can match the query with their `firstName` and `surname`.
```
/GetAdmins.php?search=Tob
```
Search results can be refined by including values which the Admins much match exactly. Exact values are given with the keyword `where` and user a CSS-like syntax where properties are separated from their values with colons and different properties are separated by semi-colons.
```
/GetAdmins.php?search=Tob&where=surname:Smith
```
Calls cannot contain empty exact value properties or value as this will return a parsing error, calls also cannot have trailing colons or semi-colons.