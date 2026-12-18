# Delhi Heritage Club — Inter-House Quiz

A single-page, offline-capable quiz for the Delhi Heritage Club Inter-House
Competition. The site uses plain HTML, CSS, and JavaScript; it needs no
installation, account, internet connection, or external service.

## Run the quiz

Open `index.html` in a modern web browser. The quiz and its questions are
contained in that file and work offline.

## Deploy on Render

The repository includes a `Dockerfile` for a Render Docker Web Service. Keep
the service's Dockerfile path set to `./Dockerfile` and its build context at
the repository root. The container serves the single-page quiz with Nginx on
Render's `PORT` (default `10000`).

## Houses

| House | Colour |
| --- | --- |
| Saptagiri House | Red |
| Vindhya House | Green |
| Aravalli House | Yellow |
| Neelgiri House | Blue |

## How to play

1. Read the quiz rules shown when the page first opens.
2. Select a house, choose between 1 and 50 teams, and confirm the team count.
3. Press **Play** to start a fresh 30-second timer for the current team.
4. Choose one of four answers. A correct answer earns one point; a wrong
   answer or a timeout earns zero points. The correct answer is revealed after
   each turn.
5. Press **Next Team** to continue. Once a house finishes, select another
   available house.
6. After all four houses finish, open the final results to see the rankings,
   winners, and any tie.

The scoreboard shows each house's running total. The current round panel shows
the team in play and round progress. Use **Reset Competition** to confirm a
reset and start a fresh competition.

## Question bank

The quiz includes questions about 22 Delhi heritage sites, with four shuffled
answer choices and a separately stored correct answer. Each group of 22 teams
receives every site once in a shuffled order. If a house has more than 22 teams,
the site list is reshuffled for another cycle; adjacent cycles do not repeat
the same site at their boundary.
