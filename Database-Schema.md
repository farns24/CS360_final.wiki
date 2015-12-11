#Database Schema

This webapp contains a mongo db collection for Users, Creations, and Menu

##User Collection
The User Collection holds the information to represent a user. The Password is not stored directly. Rather, an encrypted representation exists.

###Code representation
    new Schema({
      name: String,
      username: {type: String, index: true, unique: true},
      password_hash: String
}
###Hirarchy
* name
The Name of the user (ie. Paul Brown)
* username
The username of the user (ie. surferman432)
* passwordHash
An encrypted represntation of the Password.

##Creation Collection
The Creation Collection contains fields to track creative drink recipees
###Code
    var itemSchema = new Schema({
      user: {type: ObjectId, ref: 'users'},
      title: String,
      itemId:Number,
      optionIds:[{optionId: Number,optionValueId:Number}],
      created: {type: Date, default: Date.now},
      score: Number,
    });
###Hirarchy
* user
The user Id of the user that created the drink
* title
The user provided name for the creation (ie. 'the Half Pipe')
* itemId
The menu is organized into base items and options. Each base Item has a unique item id. The base item of the creation is refrenced by its id which is stored here.
*optionIds
Each option in the menu also has an Id. The option can also have mutually exlusive option values. (Example is size where a drink cannot be both regular and extra large) Both the option id and the option value id can be referenced in this field.
* created
Date created
*score
To support future work on ranking by frequency of ordering or user ratings.
#Menu
The menu schema is a place to store menus pulled from the fiiz server. The workflow is that the our server will query the menu every 15 minutes and store it in the database. Any client accessing the menu to build a creation will pull it from our's server's database. Following this pattern saves on overhead.
*id 
The menu Id
*menu
The menu string formatted in json.
