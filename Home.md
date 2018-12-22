# Commands
here you will find experimental/useless commands documentation
## Table of content
- [set_steamid()](#set_steamidsteamid)
- [copy_session()](#copy_session)
- [use_session()](#use_session)
- [partner_id_to_steam_id()](#partner_id_to_steam_idsteamid32)
- [toggle_messages()](#toggle_messages)
- [vote_2018()](#vote_2018)
- [cottage()](#cottage)
### `set_steamid(steamid)`
this command will set a steamID for **non-logged-in** Handlers (if used on a logged-in handler, an exception will raise).
- `steamid` can be a steamID, profileID, or trade link
can be useful if you want to use other commands without logging-in and without parameters.
```ruby
require 'steam-trade'

logged = Handler.new('username','password')
logged.set_steamid("CardExchange") # raise an exception
hash = logged.sets_count() #will return the current username badges

nonlogged = Handler.new()
hash = logged.sets_count() # will raise an exception cause no steamID given
nonlogged.set_steamid("CardExchange") # will succeed, keep in my mind you are still not logged in
hash = logged.sets_count() # will return CardExchange's badge list
nonlogged.set_steamid("nomg3r") # will succeed cause you are not logged in
hash = logged.sets_count() # will return nomg3r's badge list
```

### `copy_session()`
this command returns the Handler's [Mechanize](https://github.com/sparklemotion/mechanize) instance
```ruby
require 'steam-trade'

logged = Handler.new('username','password')
session = logged.copy_session() # will return a logged in session to steam you can use however you want using mechanize commands
nonlogged = Handler.new()
nonloggedsession = nonlogged.copy_session # gives you an empty session yo might as well call Mechanize.new
```

### `use_session()`
this gives you access to the current [Mechanize](https://github.com/sparklemotion/mechanize) instance, linked to the Handler.

This can be useful to parse steam related services (steamcommunity.com,store.steampowered..) while authenticated.

**IMPORTANT**: you are interacting with [Mechanize](https://github.com/sparklemotion/mechanize) instance, therefore you need to use mechanize's commands
```ruby
require 'steam-trade'

logged = Handler.new('username','password')
html = logged.use_session.get("https://steamcommunity.com/").content ##will give HTML with and account logged in

```

### `partner_id_to_steam_id(steamID32)`
- `steamID32` is the ID to convert into a steamID64
```ruby
require 'steam-trade'

handler = Handler.new()
puts handler.partner_id_to_steam_id(83905207) ## will output 76561198044170935

```
### `toggle_messages()`
this command is a switch to enable/disable messages from the script.

you will always receive the login messages.
```ruby
require 'steam-trade'
acc = Handler.new('username', 'password', 'shared_secret')
acc.toggle_messages()
#2018-04-27 21:41:14 +0100 :: Handler started for xxxx
#2018-04-27 21:41:21 +0100 :: logging-in
#2018-04-27 21:41:24 +0100 :: logged in as xxxxx
#2018-04-27 21:41:24 +0100 :: your steamid is xxxxx
#2018-04-27 21:41:24 +0100 :: loaded API_KEY : xxxxxx
#no more messages after this
```
### `vote_2018()`
this command will vote in the steam awards of 2018 randomly.
```ruby
require 'steam-trade'
acc = Handler.new('username', 'password', 'shared_secret')
acc.vote_2018()
```

### `cottage()`
this command will open all of the doors that are available to be opened ( winter sale 2018 )

```ruby
require 'steam-trade'
acc = Handler.new('username', 'password', 'shared_secret')
acc.cottage
```



