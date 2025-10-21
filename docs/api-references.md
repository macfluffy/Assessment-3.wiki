# Routes
The following http requests will trigger the following CRUD (Create, Read, Update, and Delete) operations:

| Table | Operations |
|-------|------------|
| `/cards` | `POST` - Adds a new card in the cards database<br>`GET` - Returns a JSON of all cards in the cards table |
| `/cards/card_id` | `GET` - Returns a JSON of the row with the primary key  <i><b><card_id></b></i><br>`PUT` or `PATCH` - Updates any of the attributes, excluding the primary key, in the row of the matching key <i><b><card_id></b></i><br>`DELETE` - This will delete the row with the matching primary key  <i><b><card_id></b></i> |
| `/collections` | `POST` - This will add a decklist to a player's collection<br>`GET` - This will give you a JSON of all decklists and the players they belong to |
| `/collections/collection_id` | `DELETE` - This will remove a decklist from a player's collection based on the matching primary key <i><b><collection_id></b></i> |
| `/decks` | `POST` - This will add a new deck in the decks database<br>`GET` - This will return a JSON of all deck names|
| `/decks/deck_id` | `GET` - This will return a JSON of the deck with the matching primary key <i><b><deck_id></b></i><br>`PUT` or `PATCH` - Update the name of a deck with the matching primary key <i><b><deck_id></b></i><br>`DELETE` - This will remove the deck from the decks database with the matching primary key <i><b><deck_id></b></i> |
| `/decklists` | `POST` - This will add a card(s) to a deck<br>`GET` - This will return a JSON of all cards in all decks |
| `/decklists/deck_id=`<i>[insert deck ID]</i>`&card_id=`<i>[insert card ID]</i> | `DELETE` - This will remove a card <i><b><card_id></b></i> from deck <i><b><deck_id></b></i> |
| `/events` | `POST` - This will create a brand new event hosted by <i><b><organiser_id></b></i> at the location <i><b><venue_id></b></i><br>` GET` - This will return a JSON of all events hosted by an organiser at a venue location |
| `/organisers` | `POST` - Create a brand new organiser and add it to the organisers database<br>`GET` - Returns a JSON of all the organisers in the organisers database |
| `/organisers/organiser_id` | `GET` - Returns a JSON of the organiser with the matching primary key <i><b><organiser_id></b></i><br>`PUT` or `PATCH` - Updates any of the attributes, excluding the primary key, of the organiser with the matching primary key <i><b><organiser_id></b></i><br>`DELETE` - Removes the organiser with the matching primary key <i><b><organiser_id></b></i><br> from the organisers database |
| `/players` | `POST` - Add a player into the players database<br>`GET` - Returns a JSON of all players in the players database |
| `players/player_id` | `GET` - Returns a JSON of the player with the matching primary key <i><b><player_id></b></i><br>`PUT` or `PATCH` - Update any of the attributes, excluding the ID, of the matching player with the primary key <i><b><player_id></b></i><br>`DELETE` - Removes player with primary key <i><b><player_id></b></i> from the players database |
| `/rankings` | `POST` - Create a new ranking for player <i><b><player_id></b></i> attending the tournament <i><b><event_id></b></i> in the rankings database<br>`GET` - Returns a JSON of all players and their results at all events |
| `/registrations` | `POST` - Create a new unique entry for a player attending an event<br>`GET` - Returns a JSON of all players attending all events |
| `/venues` | `POST` - Adds a new venue location into the venues database<br>`GET` - Returns a JSON of all venue locations in the venues database |
| `/venues/venue_id` | `GET` - Returns a JSON of venue <i><b><venue_id></b></i><br>`PUT` or `PATCH` - Update any of the attributes, excluding the primary key, of the venue <i><b><venue_id></b></i><br>`DELETE` - Remove venue <i><b><venue_id></b></i> from the venues database |

<br>
<br>

# Table Attributes
This a breakdown of the tables in the Digiscan database, with the attribute makeup of each of the tables.

| Table | Attributes | Data Type | Description |
|-------|------------|-----------|-------------|
| `cards` | `card_id`<br>`card_number`<br>`card_name`<br>`card_type`<br> `card_rarity` | `int`<br>`String`<br>`String`<br>`Enum`<br>`Enum` | <b>Primary Key</b><br>Collection number of the card<br>Name of the card<br>Type of card<br>Print rarity<br> |
| `collections` | `collection_id`<br>`player_id`<br>`decklist_id` | `int`<br>`int`<br>`int` | <b>Primary Key</b><br>Foreign Key: players.player_id<br>Foreign Key: decklists.decklist_id |
| `decks` | `deck_id`<br>`deck_name` | `int`<br>`String` | <b>Primary Key</b><br>Name given to the deck |
| `decklists` | `deck_id`<br>`card_id`<br>`card_quantity` | `int`<br>`int`<br>`int` | <b>Primary & Foreign Key</b>: decks.deck_id<br><b>Primary & Foreign Key</b>: cards.card_id<br>Copies of the card added to the deck |
| `events` | `event_id`<br>`organiser_id`<br>`venue_id`<br>`event_name`<br>`player_cap`<br>`event_date`<br>`event_details`<br>`event_status` | `int`<br>`int`<br>`int`<br>`String`<br>`int`<br>`date`<br>`String`<br>`Enum` | <b>Primary Key</b><br>Foreign Key: organisers.organiser_id<br>Foreign Key: venues.venue_id<br>Name of the event<br>Maximum player limit<br>When the event starts<br>Extra details about the event<br>Activity status
| `organisers` | `organiser_id`<br>`organiser_name`<br>`organiser_email`<br>`organiser_number` | `int`<br>`String`<br>`String`<br>`String`<br> | <b>Primary Key</b><br>Name of the organisation<br>Organiser's contact email<br>Organiser's contact phone number |
| `players` | `player_id`<br>`player_name` | `int`<br>`String` | <b>Primary Key</b><br>Name of the player |
| `rankings` | `player_id`<br>`event_id`<br>`placement`<br>`points`<br>`wins`<br>`losses`<br>`ties` | `int`<br>`int`<br>`int`<br>`int`<br>`int`<br>`int`<br>`int` | <b>Primary & Foreign Key</b>: players.player_id<br><b>Primary & Foreign Key</b>: events.event_id<br>Leaderboard rank<br>Accumulated tournament points<br>Total match wins<br>Total match losses<br>Total match draws |
| `registrations` | `event_id`<br>`player_id`<br>`registered_deck`<br>`registration_date` | `int`<br>`int`<br>`int`<br>`date` | <b>Primary & Foreign Key</b>: events.event_id<br><b>Primary & Foreign Key</b>: players.player_id<br>Foreign Key: collections.collection_id<br>Date player submitted their registration
| `venues` | `venue_id`<br>`venue_name`<br>`venue_address`<br>`venue_number` | `int`<br>`String`<br>`String`<br>`int` | <b>Primary Key</b><br>Name of the building or location<br>Street address of the location<br>Contact phone number of location |