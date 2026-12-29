# ODS Game

A desktop quiz game about the UN's Sustainable Development Goals (*ODS* in Spanish). Each game is a run of challenges that get harder as you go, and you lose on the second mistake.

Team project by four students at the Universitat Politècnica de València (UPV), from March to June 2023. The game and the code are in Spanish.

## How it plays

- There are three kinds of challenge: multiple-choice questions, hangman and hidden sentences. A fourth mode mixes them all.
- Every challenge has a time limit and is easy, medium or hard. Harder ones give more points.
- Hints cost points, and you can bank your score during a game so that you do not lose it all.
- Players have a profile with an avatar, levels that unlock new modes, statistics for each goal and rankings.

## Design patterns

| Pattern | Where | What for |
|---|---|---|
| Builder | `Builder/` | Putting together each type of game: challenges, music, sounds and images |
| Factory | `Factory/` | Creating each type of challenge from the database |
| Strategy | `Strategy/` | Scoring by difficulty, and logging in with username or email |
| Mediator | `Mediator/` | Shared logic between the challenge screens: hints, wins, losses and pop-ups |
| Repository | `Repository/` | Keeping database access away from the rest of the game |
| Singleton | `Utils/` | Current game state and database connection |

## Tech

Java 11, JavaFX 17, MySQL and Maven, with tests in JUnit and Mockito.

## Running it

The original database is no longer online, so the game needs a MySQL database of your own. Set the connection in `src/main/java/com/myodsgame/Utils/DBConnection.java`.
