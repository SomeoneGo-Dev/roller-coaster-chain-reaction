# Roller Coaster: Chain Reaction

A connected trivia game about American roller coasters. Explore physical statistics, engineering, ride operations, hidden details, modifications and construction.

## Play

Open `index.html` in a modern web browser or visit the repository's GitHub Pages site.

- Select **Play** to start a randomized run.
- Answer each question using one of four choices. The factually correct answer connects to the next question, even after an incorrect response.
- There is no timer, difficulty selection, or preset question count. A run continues until you end it or exhaust the 1,000-question bank.
- Select **Save & exit** to return to the home screen; select **Resume** to continue. Progress is stored locally when browser storage is available.
- Select **End run** to view your score and review answers. Starting a new run replaces the previous saved run.
- Keyboard controls: A–D or 1–4 to answer; Enter to continue after feedback.

## Version 1.0

Standalone HTML, CSS, JavaScript and embedded question data. No account, server, dependency, external API, or installation required. The route engine selects unused 20-question chains using the shared coaster anchors, with randomized category transitions. It can traverse all 50 chains without repeating question IDs. Browser storage is specific to the browser and origin; earlier fixed-length playtest saves are not imported.

## Question bank and limitations

All 1,000 research records are included, with explanations and source links. Structural validation does not establish that every factual claim, distractor, or semantic connection is correct. Independent factual and editorial review remains recommended. This version is ready for playtesting; deployment on the owner's GitHub account has not been tested.
