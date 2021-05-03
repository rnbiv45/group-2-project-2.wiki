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

### collect new card
**POST** `/newcard?user=user-id`

Could be time limited? "User can only get a new random card every X minutes."

### view user's cards
**GET** `/users/:user-id/cards`

### view all cards / owned cards
**GET** `/cards`
* `?type=` *monster, spell, trap etc.*
* `?element=` *earth, wind, fire water*
* `?rarity=`
* `?effects=`
* `?banned=`
* `?owned=`

### view specific card
**GET** `/cards/:card-id`

### update card
PATCH `/cards/:card-id` *admin only*

### delete card
**DELTE** `/cards/:card-id` *admin only*

## remove card from player
**DELTE** `/users/:user-id/cards/:card-id

## Deck

CRUD `/cards`

## Trade

CRUD `/decks`
