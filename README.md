![Project KATBOT](banner.png)

# Project KATBOT

A discord BOT that runs off an API you can chat to and Mess with

it remembers little things about people, and can do server tasks (make/delete channels, purge, timeout/kick/ban/unban, roles with any permissions, automod rules, most server settings, read the audit log, edit the server profile, change how people join) - **for the owner only**. the server tools are locked to the owner's user id, and that's checked in the code itself, not just asked nicely in the prompt. everyone else just gets chat + memory.

it's built small on purpose - one file, way less code than most bots, so it's easier to read and mess with. the ai is google's gemini, not chatgpt, because the free tier is actually usable.

## Setup

you need three things before the script can do its work:

1. **a gemini API key** - get one at https://aistudio.google.com/docs ( DO NOT SHARE THIS )
2. **a bot token** - go to https://discord.com/developers/applications and make an application (the steps are in "discord side of things" below), then in the Bot section hit Reset Token and grab the token ( DO NOT SHARE THE TOKEN EITHER )
3. **your user ID** - in discord's settings, search for "developer" and turn Developer Mode on. afterwards right-click your own profile on any message and hit Copy User ID, this is important

then run the Modification Script:

```
python setup.py
```

paste each thing in plainly when it asks for it, nothing else added. the script checks your python (3.10+) and your dependencies first, and asks before installing anything that's missing. at the end it actually tests both keys, so a bad paste fails right there in the open instead of later in a log nobody reads. once it's done the bot is a ready preset - it just runs.

the script also generates a fourth line for you, a `DATA_KEY`, which encrypts the data files (see below). you never type it or see it, it just has to stay in the file - if you re-run setup it keeps the one that's already there, because your data is encrypted with it.

developers can also skip the script entirely: the key lines at the top of `bot.py` are the whole config, just paste your own in (leave `DATA_KEY` empty and the bot generates one on its first run).

then whenever you want it running after that:

```
./start.sh        # linux/mac
start.bat         # windows
```

## discord side of things

setup can't do these for you, they're website toggles:

1. **make the app** at [discord.com/developers](https://discord.com/developers/applications) → New Application, name it whatever (the code calls it kat but the name is yours)
2. **invite it** to your server: OAuth2 → URL Generator → `bot` scope → pick permissions (it needs to read/send messages at minimum; admin makes the tools Just Work but you do you)
3. **intents (optional but recommended):** Bot → Privileged Gateway Intents → turn on **Message Content** and **Server Members**, then flip the two lines in the intents section of `bot.py` to `True`. without them it still works in dms and when @mentioned, it just can't read normal channel chatter or look members up by name

## how it behaves

- talks in dms, when @mentioned, and unprompted in channels named `kat`, `bot`, or `general` (change `HOME_CHANNELS` in bot.py)
- remembers up to 20 facts per person in `memory.json` - tell it stuff about yourself and it'll bring it up later. facts expire after a year; telling it the same fact again restarts that fact's year
- keeps the last ~8 minutes of chat in `channel_history.json` so conversations make sense
- tickets: anyone can ask it to open a ticket with staff. closing a ticket files it away where only staff can read it later
- spam protection: fire off messages too fast and it sends one COOLDOWN and stops answering you for a bit (3 seconds, then 30, then 300 if you keep going). the owner is exempt, and it costs no ai quota
- type `kat status` and it answers with no ai involved: version, uptime, which model is answering, cautions on file. works even when gemini is down
- it checks itself at every startup (timezone data, the data files, the owner id, the gemini models) and dms the owner if something is off
- the data files (`memory.json`, `channel_history.json`, `caution_log.json`) are **encrypted on disk**, so if one of them ever leaks on its own it's gibberish instead of everyone's facts in plain text. it buys you time to delete things, that's the point of it. the owner can still read everything through the bot: ask it to view or wipe someone's memory, or to dm you a readable export of all of it
- roles: the owner can have it create, edit, delete, assign and move roles, set their colors, and give them any of discord's permissions - the full set, nothing trimmed
- server settings: the owner can also have it change the content filter, verification level and system channel, pause invites or member dms, set up automod rules, and edit the welcome screen and onboarding (those two need a community server)
- polls: ask it to run one and it posts a real discord poll, discord counts the votes and shows the result when it ends
- if the main gemini model is out and the lite fallback is the one answering, the bot's profile status says **Flash-lite** until the main model is back. no announcement, it just shows on the profile
- once a day it checks the official repo for a newer version. if there is one, the owner gets one dm about it, update log highlights included. it never updates itself - updating is an owner command, because an update can break your own modifications. confirming is handled by the bot itself, not the ai: reply to that dm with "the word", yes, or do it, and it updates. anything else and it leaves you alone
- every message it receives and every reply it sends gets a line in `audit_log.txt` (id, username, time, text). the bot never reads that file, it's just for the owner to eyeball
- persona is one string at the top of `bot.py` (`PERSONA`), and the principles are one block right under it (`PRINCIPLES`) - change either to whatever, that's the fun part. blank the principles out and they're gone, that's on purpose

## files

| file | what it is |
|---|---|
| `bot.py` | the whole bot, one file on purpose |
| `setup.py` | the Modification Script - first-time setup, fills the key lines in bot.py for you |
| (the top of `bot.py`) | your keys live there once setup fills them in - **never commit a filled-in bot.py** |
| `memory.json` / `channel_history.json` / `caution_log.json` | its brain (such as it is), encrypted on disk. wipe through the bot, or delete the files |
| `audit_log.txt` | gets created when it runs |

## known rough edges

- the welcome screen and onboarding tools need a community server, that's a discord requirement
- if gemini is having an outage it'll tell the channel and wait, there's a fallback model but sometimes both are busy
- memory is per-user-id, so if someone changes accounts it won't know them

## community

join the community here: https://discord.gg/dBkf4s27Cr - support, questions, and hanging out

## license

GPLv3 - fork it, change it, make it cooler. mod it just for your own server and that's your business, but if you hand your version out to people, the source goes with it under the same license.
