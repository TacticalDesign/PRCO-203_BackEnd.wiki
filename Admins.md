## About
Admins are the moderators of the Challengers challenges and the Young People's profiles.

## Table of Contents
* [About](#about)
* [Properties](#properties)
* [API Calls](#api-calls)
  * [New](#new)
  * [Edit](#edit)
  * [Delete](#delete)
  * [Find](#find)
  * [Search](#search)

## Properties
Admins have the following properties:
```json
{  
    "id":"6718213224",
    "email":"tobysmith568@gmail.com",
    "password":"$2y$10$4nDLfsfys6GMKLpfqbtUtu6xrXKikPR3G9AIk0\/2fnhTxzaMBas9a",
    "firstName":"Toby",
    "surname":"Smith",
    "image":"Data\/UserPhotos\/6718213224.png"
}
```
> Note that passwords are hashed.

## API Calls

### New
To create a Admin a call just needs to contain the properties to set, any unset properties will be null. If the creation is successful the call will return the newly created Admin object. The only properties which cannot be specified are the `ID` and the `image`.
```
/GetAdmins.php?firstName=Toby&surname=Smith&email=tobysmith568@gmail.com
```
The above call creates the following Admin
```json
{  
    "id":"6718213224",
    "email":"tobysmith568@gmail.com",
    "password":null,
    "firstName":"Toby",
    "surname":"Smith",
    "image":"Data\/Photos/\6718213224.png"
}	
```

### Edit
To edit a pre-existing Admin their `ID` must be given using the keyword `edit`. If the `ID` cannot be found the call will return `false`. All the properties to be edited are also then given in any order, for example, to edit the `firstName` of a Admin a call might look like this.
```
/GetAdmins.php?edit=6718213224&firstName=Toby
```
The ID and the image the only properties of a Admin which cannot be edited. If the edit is successful the call will return the edited Admin object.

### Delete
To delete specific admins, their `ID`s need to be given with the `delete` keyword. If no matching `ID`s can be found then the call will return an empty array (`[]`). If successful, the call will return the now deleted young person objects.
```
/GetAdmins.php?delete=6718213224
/GetAdmins.php?delete=6718213224,6718212658,6718213783
```

### Find
There are a few different ways to retrieve Admins from the API, to retrieve specific Admins a request can be sent containing their `ID`s using the keyword `find`.
```
/GetAdmins.php?find=6718213224
/GetAdmins.php?find=6718213224,6718213916,6718213583
```
Calls can also be made using the value `all`
```
/GetAdmins.php?find=all
```
Incorrect `ID`s will not throw errors and will just be ignored - if there are no Admins at any of the given `ID`s then an empty array (`[]`) will be returned.

### Search
To find a Admin without giving its `ID` a call can be made to query the Admins and return all relevant results. A query needs to be at least two characters long to match with any Admins. The query is given with the `search` keyword. Searches are not case-sensitive and all given results are ordered by relevancy with the most relevant first. Admins can match the query with their `firstName` and `surname`.
```
/GetAdmins.php?search=Tob
```
Search results can be refined by including values which the Admins much match exactly. Exact values are given with the keyword `where` and user a CSS-like syntax where properties are separated from their values with colons and different properties are separated by semi-colons.
```
/GetAdmins.php?search=Tob&where=surname:Smith
```
Calls cannot contain empty exact value properties or value as this will return a parsing error, calls also cannot have trailing colons or semi-colons.