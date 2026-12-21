# CS 230: Draw It or Lose It Software Design

This repository holds the software design document I wrote for The Gaming Room in CS 230, Operating Platforms:
[CS 230 Project Three Software Design Document](CS%20230%20Project%20Three%20Software%20Design%20Document%20-%20Joshua%20Beesley.docx)

## Who was the client, and what software did they want?

The client was The Gaming Room. They had a team-based drawing and guessing game called Draw It or Lose It that was only available on Android, and they wanted a web-based version that could serve many players on multiple platforms. Each game needed one or more teams, each team needed multiple players, game and team names had to be unique, and only one instance of a game could exist in memory at a time.

## What did I do particularly well in this documentation?

I think I did well at connecting each recommendation to something the game actually needs. For example, I recommended Linux because of licensing cost and cloud support as the player count grows, and I kept the drawing library out of server memory by serving it from object storage through a content delivery network. I also tried to explain the reasoning in terms a client could follow, not only a developer.

## What was helpful about working through a design document when developing the code?

The document made me settle the structure before writing code. The requirements and the UML class diagram showed that games, teams, and players all share an ID and a name, so that code went into an `Entity` base class. They also showed that one service should own the list of games and hand out IDs, which led to the singleton pattern in `GameService`, and that searching for duplicate names was a good fit for the iterator pattern.

## What would I revise, and how would I improve it?

I would revise the design constraints and the domain model around thread safety. The document says access to the game service must be thread-safe, but in my code only `getInstance()` is synchronized. Two requests arriving together could still both pass the name check in `addGame()` or receive the same ID. I would improve this by specifying, and then implementing, synchronized add methods or concurrent collections with atomic ID counters. I would also fill in the System Architecture View with a diagram of the browser, server, database, and image storage tiers, since I described them in words but did not draw them.

## How did I interpret the user's needs, and why do they matter?

I read the requirements from both the client's and the player's point of view. The client wanted to reach more platforms without maintaining a separate app for each one, so I designed one responsive web application. Players need a fair game on any device, so the server controls the timers and game state, and a player whose connection drops can rejoin the round. Considering user needs matters because software can meet its technical requirements and still fail if it is slow, confusing, or unfair to the people using it.

## How did I approach designing the software, and what would I do in the future?

I started with the requirements and constraints, modeled the objects and their relationships, compared the operating platforms, and then made recommendations for storage, memory, networking, and security. For a similar application I would follow the same order, and also draw the architecture and data flow early, think about running on more than one server from the start, and build a small prototype to test the riskiest parts, such as keeping timers in sync across devices, before committing to the design.
