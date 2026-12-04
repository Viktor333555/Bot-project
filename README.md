# Civ V lobby bot

A bot that runs *Civilization V* by itself: it hosts a multiplayer lobby, posts advertising messages in the lobby
chat, reads the chat with OCR and answers questions, and re-hosts the lobby or restarts the game on a timer, around
the clock. Written in C# (.NET 9, Windows).

<!-- TODO: add a GIF of the bot hosting a lobby and answering in chat, e.g. docs/demo.gif:
![The bot hosting a lobby and answering in chat](docs/demo.gif) -->

## What it does

1. Starts Civ V (DirectX 9) if it is not running, and brings its window to the front.
2. Finds out which screen the game is on by reading text on the screen with OCR, then clicks its way to
   *Multiplayer setup*.
3. Hosts a lobby with the configured name and a saved game setup.
4. In the lobby: posts the advertising messages, scans the chat every few seconds, and answers messages that contain
   a trigger word (`RespondIf`), e.g. when a player connects.
5. Re-hosts the lobby every `TimeBetweenRelobby` minutes and restarts the whole game every `TimeBetweenGamerestart`
   minutes (or when Civ stops responding), so it can run unattended.
6. Logs restarts, re-lobbies and connected players to a Firebase database, from which it can also load its settings.

## How it works

| File | Role |
|---|---|
| `program.cs` | Start-up checks and the main loop: host lobby → advertise/answer → re-host / restart |
| `ScreenIdentification.cs` | Works out the current screen from on-screen text, and the path of buttons to reach another screen |
| `ImgToTextOCR.cs` | Screenshots a part of the screen and reads it with Tesseract OCR (`tessdata/eng.traineddata`) |
| `LocationData.cs` | Screen positions of buttons and text areas |
| `mousecontrol.cs`, `BotActions.cs` | Mouse moves, clicks and typing (plus AutoHotkey scripts for keys the game needs) |
| `BotChatLogic.cs` | Parses the chat into user + message, posts the adverts, picks the answers |
| `Timekeeping.cs` | Timers for re-hosting the lobby and restarting the game |
| `Settings.cs` | Reads `settings.txt` (and Firebase) |
| `Databasecommuncation.cs`, `BotStats.cs`, `log.cs` | Firebase logging, stats and log files |
| `verysimplefrontend.cs`, `ClickIndicator.cs` | Debug window with the console output, and markers that show where the bot clicks |

<!-- TODO: how the screen detection / OCR works in more detail, problems you solved -->

## Settings (`settings.txt`)

One `name ::: value` per line, e.g. `LobbyName ::: "My lobby"` or `RespondIf ::: "discord" ; "Join us at ..."`.
The main ones:

| Setting | Meaning |
|---|---|
| `path` | Path to the Civ V DirectX 9 exe |
| `BotName`, `Bot-Region`, `LobbyName` | Names shown in the lobby list and in the stats |
| `msg` | An advertising message (one line per message) |
| `RespondIf` | `trigger ; answer` — the answer is posted when a chat message contains the trigger |
| `TimeBetweenRelobby`, `TimeBetweenGamerestart` | Minutes between re-hosting the lobby / restarting Civ |
| `ScanChatEvery`, `SleepBetweenMsgCycles` | How often the chat is read / the adverts are posted |
| `Botspeed`, `OCRoffset` | Click speed, and an offset for the OCR areas |
| `debugmode` | `true` opens the debug window |

<!-- TODO: an example settings.txt -->

## Run it

Needs Windows, *Civilization V*, the [.NET 9 SDK](https://dotnet.microsoft.com/download) and
[AutoHotkey](https://www.autohotkey.com/). The bot uses fixed screen positions, so Civ must run at the resolution
the positions in `LocationData.cs` were made for.

```bash
dotnet run
```
