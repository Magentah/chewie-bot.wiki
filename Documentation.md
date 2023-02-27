# Feature overview 

## Song queue

For keeping track of songs to play, songs can be added to the song queue. This happens either automatically (for donations) or through commands.  
Songs can be added from Youtube and Spotify URLs (if configured).

The song queue can be seen by anyone in the web UI. For displaying on stream, the current song title can be integrated per browser source (https://example.com/#currentsong).

## Song list

Provides access to a list of all songs that can be requested. Can be viewed in the web UI.

Random song titles can be selected using the !random command.

## Points and leaderboard

Points can be attained by redeeming channel points, donating, donating bits, subscribing or gambling. Anniversary resubs (12 months, 24 months etc.) give bonus points.

Users with the most points will be displayed on the leaderboard.

## Cards

Users can collect trading cards. For getting a new random card, users can use the redeem command. Cards can be traded with other users or recycled (= exchanging duplicate cards for a small amount of points).

By default, there is a limit of cards that can be redeemed per week (new week always starts on Monday).

## Commands

Custom commands that output certain information can be added (for details see below).

Additional to commands, it is also possible to create command aliases which execute existing commands. Aliases can include arguments that are passed to the command when executing.

## Achievements

For certain events, achievements can be configured that are awarded to users as soon as a certain amount of something is reached. 

Awards can be seasonal and are then awarded at the end of a season. When an accouncement message is provided, the message will be posted to the chat when the achievement has been awarded (messages can include a `{user}` and `{amount}` variable).

## VIP gold

VIP gold status allows users to request songs directly through the bot. By default, VIP gold status is valid for a certain amount of time, but it is also posssible to add permanent VIP gold requests.

VIP gold status is added when
* User donates 50 USD. Adds 4 weeks. Requires that user name in donation matches Twitch user name in chat, otherwise gold VIP needs to be added manually.
* User subscribes with T3. Adds 2 weeks.
* User gets a T3 gift subscription. Adds 1 week to the giver and 1 week to the user who got the gift.

When gold VIP is given to the user, it starts at the day of the subscription and ends within 7 days (× number of weeks). So a subscription started on Monday is valid until Sunday (inclusive), a subscription starting on Tuesday is valid until Monday (inclusive). This means that a user has always 7 days time to make a request independently of when the subscription starts. However, if subscription starts on Friday and a request is made that day, the user cannot make another request before Friday next week.

When permanent VIP gold is given to the user, it adds one permanent request and one week of regular VIP gold. When a goldsong is then used, it will always decrease the amount of permanent requests by one (if any are left), independently of a regular VIP gold. This way getting a permanent request will not void an active (or added later) VIP gold status.

### Example
| Event                                                  | VIP valid until  | VIP permanent requests | Last request made | Earliest next request |
|--------------------------------------------------------|------------------|------------------------|-------------------|-----------------------|
| April 1st (Thu): User gets 1 month (= 4 weeks) of gold | April 28th (Wed) | 0                      |                   |                       |
| April 2nd (Fri): User requests a song                  | ""               | ""                     | April 2nd (Fri)   | April 8th (Thu)       |
| April 5th (Mon): User gets one permanent request       | May 5th (Wed)    | 1                      | ""                | ""                    |
| April 8th (Thu) User requests a song                   | ""               | 0                      | April 8th (Thu)   | April 15th (Thu)      |


## Additonal features

The following features are available (see command documentation for further details):

* Quoting system
* Auction
* Games

# Commands

## Games

### Arena

How the game works:

1. First user starts a tournament with !startarena (only allowed for mods).
2. Any amount of users can join with !joinarena (waiting 2 minutes for participants to enter)
3. 1st, 2nd and 3rd place will be determined and awarded with points, a minimum of 4 participants is required.

#### !startarena `<wager>`
Starts arena with a certain entrance fee.
Requires mod permissions or higher.

#### !joinarena
User joins an arena event with the determined entrance fee.

### Auction

How it works:
1. Mod starts auction with `!auction <minamount> "<item>" <duration>`
2. Any amount of users can join with `!bid <amount>` while auction is running. Adds an additonal 20 seconds to the timer if a bid has been made near the end of the auction.
3. Winner is user with highest bid.

#### !auction `<minamount> "<item>" [optional <duration>]`

Starts a new auction with a minimum bid (can be 0), an item (single word) and a maximum duration in minutes. If no duration is specified, the auction ends when manually closed. Requires mod permissions or higher. "Item" should be quoted (at least if it contains a space).

#### !auction `close`
Closes an auction and announces the highest bidder. Requires mod permissions or higher.

#### !bid `<amount>`
User places a bid with specified amount in the current auction. Adds 20 seconds to the duration of the auction if bid has been placed near the end of the auction.

### Duel
How the game works:

1. First user announces a duel (simple rock, paper, scissors game).
2. Targeted user (or any user if no target has been specified) can use !accept to participate.
3. Each user announces a weapon choice to the bot (per whisper).
4. When the time limit has passed, the result of the duel is determined. If one user has not set a weapon, the duel is cancelled. If both users use the same weapon, duel ends in a draw and both users lose some points. Otherwise one of the users wins the points.

#### !duel `<username> <wager>`

Starts duel against a specific user. Targeted user needs to use !accept for the duel to start.

#### !duel `<wager>`

Starts duel with the specified wager. Any user (but only one) can use !accept to participate.

#### !accept

Used to participate in the duel.

#### !rock, !paper, !scissors

Command to set weapon choice, needs to be whispered to the bot.

### Bankheist
How the game works:

1. First user starts a bankheist with `!bankheist <amount>`
2. Any amount of users can join using `!bankheist <amount>` (each user can choose an individual amount).
3. After the time has passed, the heist is initiated. Users will win (get a certain percentage their points bonus) or lose (lose all points that have been put in) randomly.

Bankheist messages need to be configured in the UI. When multiple messages are added for a single event type (for example "everyone wins"), one of them is randomly selected. Messages for "everyone loses" can include "sudoku" to trigger a special outcome.

#### !bankheist `<amount>`

Starts or joins a bankheist with a certain amount of chews as wager.

### Cards

#### !redeemcard `[<number of pulls>]`

Redeems a random card. Deducts a configurable amount of points (1000 per default). Limited to a certain number of cards per week. By providing a number of pulls, more than one card can be pulled at once.

#### !offer `<card> <wanted card or amount chews> [<target user>]`
#### !trade `...`
#### !acceptoffer
#### !accepttrade

Offers a card the user owns for trading. Cards can be traded for any other named card or a certain amount of chews. A trade will be completed if another user uses !acceptoffer.  
If a target user has been specified, only the named user can accept the trade.

#### !recycleCard `<card name> [<amount>]`
#### !recycle `<card name> [<amount>]`

Disposes of the card specified and grants a certain amount of points (300 by default) in return.
If an amount is specified, all cards of a kind (max. the amount specified) except one will be recycled. Recycling the last card in possession requires an extra call to !recycle with amount 1 or no amount specified.

#### !redeemupgrade `<card name>`

If available, exchanges a certain number of cards (by default 100) with an upgrade of that card. 

## Administration

#### !setreadonly `1|0`

Enables or disables read-only mode. If enabled, users can no longer gain or lose points, meaning that all commands which would do that are disabled (including UI and rewards for donations etc.). Outputs the current state when no argument is given.  
Requires mod permissions or higher.

#### !addalias `<name> <command> [optional <arguments>]`

Adds an alias (`<name>`) for an existing command (`<command>`) which can be called with a list of arguments (optional). Requires mod permissions or higher.

#### !addcmd `<name> <message>`
#### !editcmd `<name> <message>`

Adds/edits a command that outputs a specified message. Requires mod permissions or higher.

Text commands can use the following variables in messages:
* Placeholders like {1}, {2} etc. will be filled with arguments provided to the command. If these variables are used in the text, the command text will not be displayed if arguments are missing.
* {uptime}: Current stream uptime
* {time}: Local time according to the time zone configured in the bot
* {count}: Outputs the number of times the command has been used
* {username}: Name of the user calling the command 
* {userfromargument}: If one of the command arguments indicates a user name (prefixed with @), this variable will contain the user name (without @). Otherwise, variable content will be the first argument.
* {userlaststreaming}: Will output the stream category of the user in {userfromargument}.
* {userfollowage}: Will output the follow age of the current user / user in {userfromargument}.
* {useroruserfromargument}: Will output the current user or user in {userfromargument}.
* {streamtotal[7|30]}: Will output the total time streamed the last 7 / 30 days.
* {streamaverage7[7|30]}: Will output the average duration per stream for the last 7 / 30 days.

#### !delalias `<name>`

Deletes a command alias (see !addalias). Requires mod permissions or higher.

#### !delcmd `<name>`

Deletes a text command (see !addcmd). Requires mod permissions or higher.

#### !renameuser `<oldname>` `<newname>`
#### !rename `<oldname>` `<newname>`

Renames a user in the database. To be used when user has changed the Twitch user name. Requires mod permissions or higher.

If database already has a user with the new user name, points of that user will be added to the old user, new user will be deleted and old user will be renamed.

## Quotes

#### !addquote `<author>` `<text>`

Saves a quote to the database with author (the person who said it), text and date.

#### !delquote `<id>`

Deletes a quote with the given ID from the database.

#### !quote

Posts a random quote from the database to the chat.

#### !quote `<search>`

If an ID is given, posts the quote with the ID in chat. Otherwise searches for a quote that contains the given term.

## VIP

#### !addpermanentvip `<user> <amount>`
#### !addpermavip `<user> <amount>`

Adds a number of permanent VIP requests to a user. Also increases the VIP expiry by `<amount> * one week`. Requires Broadcaster permissions or higher.

#### !addvip `<user> <weeks>`

Adds a number of gold VIP weeks to a user. Requires Broadcaster permissions or higher.

#### !vip
#### !vip `[<user>]`

Outputs VIP status information for a user. This includes number of permanent VIP requests, VIP expiry date and date of last VIP request made.  
"User" argument can only be used by mods to check the status of any user.

#### !goldsong `<url> [<comments>]`

Adds a song to the song queue if VIP gold status is active. Optional comments can be provided for the broadcaster.

## Points
#### !add `<user> <amount>`
#### !addpoints `<user> <amount>`
#### !addchews `<user> <amount>`
#### !remove `<user> <amount>`
#### !removepoints `<user> <amount>`
#### !removechews `<user> <amount>`

Adds/removes the specified amount of points to the target user. Requires moderator permissions or higher. `Amount` always has to be a positive number.

#### !checklosses `[<event>]`
#### !checkwins `[<event>]`

Outputs information for the current user about how many points have been lost/won/total for a specific event type. "event" argument is optional and will display amounts for all game events if not specified (use * for all event types).  
Event types (among others) are: duel, arena, bankheist, give.
It can also be used to check the amount of points that have been added for specific events like "sub", "giftsub" (when giving), "pointrewardredemption", "bits".

#### !give `<user> <amount>`

Gives the target user the specified amount of points (removes points from the giving user).

#### !points `[<user>]`
#### !chews `[<user>]`

Displays the amount of chews of the given user user. "User" argument can only be used by mods to check the points of any user.

#### !top `[<number>]`

Displays the top 10 or `<number>` (max. 25) users with the highest amount of points (showing rank, username and points).

## Tax

#### !taxboard `<number>`

Displays the top 10 or `<number>` (max. 25) tax payers (by amount paid).

#### !taxstreak `<number>`

Displays the top 10 or `<number>` (max. 25) tax payers (by longest streak).

#### !mytax

Displays current and max tax streak, as well as total number of taxes paid for the current user.

## Song requests / queue

#### !song
#### !currentsong 

Outputs the first song in the song queue and its requester in chat.

#### !lastsong 

Outputs the previously played song in the song queue and its requester in chat.

#### !playedToday

Outputs the number of songs played this stream (or last stream if stream has ended).


#### !myQueue `[<user>]`
#### !mq `[<user>]`

Outputs the songs in queue and their positions for the current or specified user.

#### !addsong `<url> [optional <for user> <comments>]`

Adds a new song to the song queue. Requires mod permissions or higher. Optional comments are displayed in the queue for the broadcaster.

#### !lastrequest `<search subject>`

Searches the history of song requests for a song that matches the search criteria and outputs the last time it has been requested and by whom. If the song found has been requested more than once, also shows a counter (only exact same song titles).

## Songlist

#### !random
#### !random `<genre or tag>`
#### !random `<search subject>`

Selects a random (of all / by genre / by search subject) song from the song list and puts it into chat.

#### !randomfav
#### !randomfav `<genre or tag>`
#### !randomfav `<search subject>`

Selects a random (of all / by genre / by search subject) song from the user's favorite songs and puts it into chat.

#### !randomuserfav `<username>`
#### !randomuserfav `<username>` `<genre or tag>`
#### !randomuserfav `<username>` `<search subject>`

Selects a random (of all / by genre / by search subject) song from a specific user's favorite songs and puts it into chat.

#### !hassong `<search subject>`

Checks if a song according to the search subject exists in the song list.


## Other

#### !announce `<command name>`

Outputs the message of the command (must be a text command or alias) as an announcement in chat /announce).

#### !explain `<command name>`

Outputs description and usage of a command. For text commands, outputs the text and configuration.

#### !redeemclap
#### !redeemcatjam
#### !redeemcomfy

Triggers an animation and removes 50 (by default) points from the user.

#### !sudoku
#### !sudoku <username>

Commit sudoku (get timed out). When used with a parameter, the command is applied to a specific user.  
This command is also invoked when messages contain "seppuku", "subaru" or similar words.

#### !myStats `<SongRequest|Sudoku|Redeem|SongPlayed|Songlist|Cards>`

Displays the number of times an event has happened for a user (for achievement progress tracking mainly).