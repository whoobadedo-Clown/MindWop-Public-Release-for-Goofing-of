# MindWop

**A 3D, third-person, Rounds-style PvP roguelike about dreamers who fight in dreams.**

You play a "dreamer" with a Mind Cannon (a gun), a sword and a body. Rounds are short. When one ends, the losers pick a new card, so every match keeps changing and nobody stays on top for long. Mash-up of ideas, made with Godot 4.7 and a lot of drawing. game is heavily inspired by Rounds in its sort of premise, which was the goal to make a sorta 3d rounds like.
Rounds is simple and fun and rather straight forward, i fear this project may have gotten out of hand and got a bit too complicated, but my goal was to design a sorta concept that opend up the space and movement with more player control and expression. 

the current issues i think is players feel too floaty, and bullets are rather slow, making the Time to kill rather long, as well as players base hp being a bit too much. there are elements I'm happy with like the visuals though they need work in some areas, and the UX still just looks strange, that's on my part I'm really bad at UX.

theres still things i want to change but would love player feedback.
still lots of bugs and other things that need work.

there is a half baked single player mode but i didn't get too far into designing it and its really Rough, its also using a lot of placeholder models, Play at your own risk.

theirs local split screen set up if you want couch play. its a bit rough too.

and online and steam support, lobby search. the pvp online is the most complete.
| | |
|---|---|
| ![A dreamer crouching in a giant grid bowl](screenshots/grid-bowl.png) | ![A dreamer covered in sticky notes on the moon](screenshots/sticky-notes.png) |
| ![A dreamer sitting on a chair in a brick maze](screenshots/chair.png) |

![A tiny dreamer in front of a huge red city](screenshots/red-city.png)

## What you do

- **Fight in rounds.** The last dreamer (or team) standing wins the round. Losers choose a new card. First to the points target wins the match, then everyone starts over.
- **Cards change everything.** Cards change your gun, your sword and your body: how bullets leave, fly, hit and fade, and what you can do in the air, on walls and in water. Each card sits in a socket, so where you put it matters.
- **Lots of ways to play.** Last man standing, team death match, capture the flag, domination, king of the hill, infection tag, co-op survival against waves of enemies, and Pong (a huge orb that is the only thing that can hurt you).
- **Online or on one screen.** Up to 16 players online (host and join, with Steam), local split-screen co-op, or single-player survival.
- **Make your own dreamer.** A big character editor: body, parts, clothes, hair, faces, poses, voices and your own drawings. Draw your own spray-paint emotes (they can even animate), and make your own enemies and prefabs.

## Download

Go to the [Releases](../../releases) page, download the latest `MindWop....zip`, unzip it somewhere and run `MindWop.exe`. Windows, 64-bit. No installer.

This is an early, work-in-progress build made for goofing around with friends: expect bugs, and expect things to change.

## Is it safe? (Windows says it found a virus)

Yes, but you are right to check. MindWop is not signed with a paid code-signing certificate and each new build of a new, small game has no "reputation" with Windows yet, so Windows Defender or SmartScreen sometimes flags it, or even removes it. This is a known false positive for small games made with the Godot engine. It happens for plenty of harmless games.

What you can do:

- **Check what you got.** The SHA-256 of the current download is below. In PowerShell: `Get-FileHash MindWop0.9.98.99.zip`. If it matches, it is the file that was uploaded here.
- **Scan it yourself** on [virustotal.com](https://www.virustotal.com). One or two vendors flagging a game as a generic "Trojan" or "heuristic" detection, and the rest clean, is the usual false positive.
- **If Defender removes it,** open Windows Security > Virus & threat protection > Protection history, restore it, and add the folder to the exclusions if you trust it. If you would rather not, do not run it.
- **SmartScreen "unknown publisher":** click "More info", then "Run anyway".
- The game does not ask for admin rights. It only goes online for the multiplayer you start yourself (through Steam or GD-Sync).

Current download: `MindWop0.9.98.99.zip`
`SHA-256: E1EC18D957EEFFAAC9414BAF9C3C707CEE4452CCD8D4D8DACCA9F72BDE1550F7`
(`MindWop.exe` inside: `0AF890A989E495CEEE7570213CBBDCB880504B3EEC6252E49160A41F587F2092`)

If you are a Windows or antivirus vendor: this is a false positive, and we have no way of fixing it on our side other than submitting the file to you; please whitelist it.

## Made with

[Godot Engine](https://godotengine.org) 4.7, GDScript, GodotSteam and GD-Sync. 

Claude Code did all the programing :/ i cuck coded it but all the art and animation is mine, granted there is some place holder models that im working on replacing.

This project in the end was just a concept and something i wanted to play with friends, and maybe intrest others in the idea or concept whether that be to encourage them to design their own idea or version or not.

Personally I've spent a majority of my life doing art and i need to start learning to code. Time and life get in the way though and i believe my interests are shifting in other directions from game development so the amount of time i actually have to dedicate to game design is rather limited.

if I'm able to get this more fleshed out I want to get higher actuall musicians to make some tracks for the game atm its all AI : /
