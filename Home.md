# O2M blind test how to 

## For blind tests players

### How to print the rules

To print the rules use the `!bt rules` command

### How to join a blind test

Blind tests in o2m uses two channel a textual one and a vocal one.

After a guild member inits the blind tests,you must join **both** *vocal* channel and *textual* channel.

Use the the command `!bt join` in the textual channel to join the blind test, the bot will add a :ok_hand: reaction to your message in response.

### How to play ?

After joining and when everything is ready, the blind test master will start the session. Listen to the music played in the vocal channel and write down your answer in the textual channel.

4 types of response will work 

- `artist title`
- `title artist`
- `artist`
- `title`

The first player finding artist or title or both earned points : 

- **both** : you find both the artist and the title in the same message, 8 points
- **artist** : you find the artist, 2 points
- **title** : you find the title, 3 points

The bot will interact with the channel using reaction emoji.

### How to pass the song ?

If you want to pass the song use the `!bt pass command`.
To skip to the next guess, you must **wait** until **everyone** decides to skip. The funny thing is that, even if you passed, you can always participate for the current guess.

### How to... ?

#### See rankings

`!bt ranking`

#### Leave a blind test

`!bt leave`

#### See if a blind test is running ?

`!bt status`

#### Get help ?

`!bt help`

## For blind tests authors

### How to initialize a blind test ?

o2m uses `youtube-dl` and `ffmpeg` to get the song data and blind tests are playlists formated in a **CSV** file.

Each line in the CSV file (except the one starting with `#` considered as comments), is a blind test entry.

Each line **must be** in the form `url.youtube.com,artist,title`.

Both the **artist field** and the **title field** support aliases separated with `|`, for example

```
https://youtu.be/Tq8u0uDK61E,between the buried and me|btbam,condemned to the gallows
```

Time shift is also supported, 

```
https://youtu.be/Tq8u0uDK61E?t=143,between the buried and me|btbam,condemned to the gallows
```

When your file is ready, start a private conversation with the bot and upload the file as attachement of the current message, add `!bt init` in the message description to trigger the blind test init.

o2m will start downloader process, send message to textual channel, join the vocal channel and informs about downloader updates.

#### Advanced customization

A magic configuration line can be added (first playlist line) to change blind test rules and configuration.

`!customize,f1:=value,f2:=value,guess_duration:=X,transition_duration:=Y,f1_scoring:=value,f2_scoring:=value,both_scoring:=value`

Where

- `f1` describe first field value (defaulted to **artist**)
- `f2` describe second field value (defaulted to **title**)
- `f1_scoring` describe points when first field value is found (defaulted to **2**)
- `f2_scoring` describe points when second field value is found (defaulted to **3**)
- `both_scoring` describe points when both field are found (defaulted to **8**)
- `guess_duration` to change guess duration (in seconds, defaulted to **45s**)
- `transition_duration` to change transition duration (in seconds, defaulted to **15s**)
- `error_threshold` to change error rate when gessing (in %, from 0 to 100, recommended range 5+% to -20%)

To illustrate

`!customize,f1:=artist,f2:=title,guess_duration:=45,transition_duration:=15`

Note that except for `!customize`, key/value pairs order does not matter.

If you omit some key/value pairs, defaults will be used.

### How to validate a playlist file

1. start a private discussion with the bot


2. attach the csv file with a content message equal to `!bt check`

![!bt check](./img/check.png)

3. and voila

![!bt check](./img/valid.png)

If an error occured, a best effort error message try to will explain the failure.
Contact an administrator if needed.

### How to start a blind test ?

When everything is ready, o2m will send a message in the textual channel to informs everyone that it's ready to go.

Starts the blind test with

```
!bt start
```

### How to destroy a blind test ?

By default a blind test leave after the last guess so eveyone can fetch ranking. To destroy it use `!bt destroy` at any time.

### How to create a blind test event ?

Using the new sechedule event feature, you can now create blind tests events directly from the bot.

```
!bt events create 2022-11-29@22:00 My super blindtest !"
```

With the date formated as `YYYY-11-DD@hh:mm`

You can now use `!bt events list` to list all events. Now, users can freely join the event by using the Discord UI.

When a blind test is about to start, just launch `!bt events start @ID` where ID comes from `list` command. Doing so will auto-join all users for this event to the party.
