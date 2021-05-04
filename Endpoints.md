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

---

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
**PATCH** `/cards/:card-id` *admin only*

### delete card
**DELETE** `/cards/:card-id` *admin only*

### collect new card
**POST** `/users/:user-id/cards`

Could be time limited? "User can only get a new random card every X minutes."

### view user's cards
**GET** `/users/:user-id/cards`

### remove card from player
**DELETE** `/users/:user-id/cards/:card-id`

---

## Deck

### create new deck attached to user
**POST** `/users/:user-id/decks`

### get deck attached to user
**GET** `/users/:user-id/decks/:deck-id`

### update deck attached to user
**PATCH** `/users/:user-id/decks/:deck-id`

### remove deck attached to user
**DELETE** `/users/:user-id/decks/:deck-id`

---

## Trade

*TBD*
