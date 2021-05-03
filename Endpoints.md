# Endpoints

## User

### register
**POST** `/register`

### login
**POST** `/login`

### logout
PUT `/logout`

### get all users
**GET** `/users`

### get specific user
**GET** `/users/:user-id`

### update user
PATCH `/users/:user-id`

### ban user
**DELETE** `/users/:user-id` *admin only* 

## Card

### add new card
**POST** `/cards` *admin only*

### view all cards / owned cards
**GET** `/cards`
* `?type=` *(monster, spell, trap, etc.)*
* `?element=` *(earth, wind, fire water)*
* `?rarity=` *(common, uncommon, rare, legendary, etc.)*
* `?effects=` *(quick, flying, guardian, etc.)*
* `?banned=` *(true, false)*
* `?owned=` *(true, false)*

### view specific card
**GET** `/cards/:card-id`

### update card
PATCH `/cards/:card-id` *admin only*

### delete card
**DELTE** `/cards/:card-id` *admin only*

### collect new card
**POST** `/users/:user-id/cards`

Could be time limited? "User can only get a new random card every X minutes."

### view user's cards
**GET** `/users/:user-id/cards`

## remove card from player
**DELTE** `/users/:user-id/cards/:card-id

## Deck

**CRUD** `/cards`

## Trade

**CRUD** `/decks`
