# Huroof | لعبة حروف

An Arabic letters trivia game for two teams, played on a shared screen. Teams answer questions to claim hexagons on a board of Arabic letters.

لعبة أسئلة وحروف لفريقين على شاشة واحدة.

![Game board](screenshots/board.png)

<p>
  <img src="screenshots/setup.png" width="48%" alt="Team setup screen">
  <img src="screenshots/question.png" width="48%" alt="Question screen with timer">
</p>

## Features

- Two teams with custom names and colours
- Seven stages, each with its own set of questions
- A 5 × 5 hexagon board filled with 25 random Arabic letters
- Question screen with a typing effect and a countdown timer
- Progress is saved in the browser, so the board survives a page refresh

## Tech stack

HTML, CSS and JavaScript, with no framework or build step. A GitHub Actions workflow deploys it to GitHub Pages.

## Run locally

Download the repository and open `index.html` in a browser.

## Controls on the question screen

| Key | Action |
|---|---|
| Enter | Start or pause the question |
| Shift | Start the question, or show it in full |
| Space | Start the countdown |

After an answer, click the name of the team that got it right. The letter takes that team's colour.
