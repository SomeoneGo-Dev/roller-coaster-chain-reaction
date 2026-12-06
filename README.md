# Roller Coaster: Chain Reaction

A connected trivia game about American roller coasters. Explore physical statistics, engineering, ride operations, hidden details, modifications and construction.

## Play

Open `index.html` in a modern web browser or visit the repository's GitHub Pages site.

- Select **Play** to start a randomized run.
- Answer each question using one of four choices. The factual correct answer connects to the next question, even after an incorrect response.
- There is no timer, difficulty selection or preset question count. A run continues until you end it or exhaust the 1,000-question bank.
- Select **Save & exit** to return to the home screen; select **Resume** to continue. Progress is stored locally when browser storage is available.
- Select **End run** to view your score and review answers. Starting a new run replaces the previous saved run.
- Keyboard controls: A–D or 1–4 to answer; Enter to continue after feedback.

## Deploy on GitHub Pages

1. Sign in to [GitHub](https://github.com/) and create a new repository called `roller-coaster-chain-reaction`. Choose Public for GitHub Free. Leave repository initialization options unchecked.
2. On the new repository's page, choose the link to upload an existing file (or **Add file → Upload files** if the repository already contains files).
3. Upload `index.html` and `README.md` into the repository root, not a subfolder. Commit the files to `main`.
4. Open **Settings → Pages**. Under **Build and deployment**, choose **Deploy from a branch**; select `main` and `/ (root)`, then Save.
5. Once deployment succeeds, open **Settings → Pages → Visit site**. The default project URL is `https://YOUR-USERNAME.github.io/roller-coaster-chain-reaction/`.

Keep other game repositories unchanged. Each project can have a separate GitHub Pages URL. Only `index.html` is needed at runtime; this README documents the project.

Official documentation: [Create a Pages site](https://docs.github.com/en/pages/getting-started-with-github-pages/creating-a-github-pages-site) · [Configure the publishing source](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site).

## Version 1.0

Standalone HTML, CSS, JavaScript and embedded question data. No account, server, dependency, external API or installation required. The route engine selects unused 20-question chains using the shared coaster anchors, with randomized category transitions. It can traverse all 50 chains without repeating question IDs. Browser storage is specific to the browser and origin; earlier fixed-length playtest saves are not imported.

## Question bank and limitations

All 1,000 research records are included, with explanations and source links. Structural validation does not establish that every factual claim, distractor or semantic connection is correct. Independent factual and editorial review remains recommended. This version is ready for playtesting; deployment on the owner's GitHub account has not been tested.
