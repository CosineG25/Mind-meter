MindMeter
MindMeter is a browser-based quiz application that lets users build a mixed-subject quiz by choosing three areas of interest. Each quiz contains 30 randomly selected questions and has a 20-minute time limit.
Features
8 quiz categories: Current Affairs, English, General Science, General Aptitude, Python, Java, C, and Web Development (HTML/CSS/JavaScript).
Custom quiz selection: Choose exactly three categories before starting.
Randomized questions: 10 questions are selected at random from each chosen category.
Timed attempt: A 20-minute countdown starts when the quiz begins. The quiz is submitted automatically when the timer reaches zero.
Question navigation: Move between questions with Previous and Next, or jump directly using the question palette.
Answer controls: Select an answer, clear a response, or mark a question for review.
Section tabs: Jump to the beginning of any selected category.
Progress palette: Quickly identify answered, marked-for-review, and unanswered questions.
Result summary: View a percentage score for each selected category.
Answer review: Check your selected answer, the correct answer, the result, and the available explanation for every question.
Five visual themes: Blue Ocean, Purple Sunset, Emerald Green, Orange Sunrise, and Gray Elegance.
Responsive layout: The interface includes layout adjustments for narrower screens.
Quiz categories
Category shown in the app	Question bank in the source code
Current Affairs	`currentAffairsQuestions`
English	`englishQuestions`
General Science	`generalScienceQuestions`
General Aptitude	`aptitudeQuestions`
Programming in Python	`pythonQuestions`
Programming in Java	`javaQuestions`
Programming in C	`cQuestions`
Web Dev (HTML/CSS/JS)	`webQuestions`
Technology
HTML5 – page structure
CSS3 – layout, responsive styling, animations, and themes
Vanilla JavaScript – question selection, quiz state, timer, navigation, scoring, and answer review
There is no backend, database, build process, package installation, or environment-variable configuration required. The Montserrat font is loaded from Google Fonts when an internet connection is available; the page uses a sans-serif fallback when it is not.
Project structure
```text
mindmeter/
├── assets/
│   └── logo.png
├── index.html
├── script.js
├── styles.css
└── README.md
```
Keep `index.html`, `script.js`, and `styles.css` in the same root folder. Keep the logo at `assets/logo.png`; the page refers to these files using relative paths.
Run locally
Option 1: Open directly
Download or extract the project.
Open the `mindmeter` folder.
Double-click `index.html`.
The app should open in your default modern web browser.
Option 2: Use Visual Studio Code and Live Server
Open the `mindmeter` folder in Visual Studio Code.
Install the Live Server extension if it is not already installed.
Right-click `index.html` in the Explorer panel.
Select Open with Live Server.
Option 3: Use Python's built-in local server (optional)
Python is not an app dependency; this is just another way to serve the static files locally. Open a terminal in the project root and run:
```bash
python -m http.server 8000
```
On Windows, `py -m http.server 8000` may be used instead. Then visit:
```text
http://localhost:8000
```
Stop the server with `Ctrl + C` in the terminal.
How to use MindMeter
Open the app and choose exactly three quiz categories.
Select one of the five themes, or keep the default Blue theme.
Select Generate & Start.
Answer the 30 questions before the 20-minute timer ends.
Use Previous, Next, or the question palette to move around.
Use Clear Response to remove the current answer.
Use Mark for Review & Next to flag a question and move forward.
Select Submit Quiz to finish early, or allow the timer to submit automatically.
Review your category-wise percentages and select Check Answers to see the correct answers and explanations.
Built-in quiz settings
The current quiz configuration is defined in `script.js`:
Setting	Current value	Where to find it
Number of categories to select	3	Section-selection change handler; `selectedSections.length !== 3`

Questions per selected category	10	`generateQuizQuestions()`; `shuffleArray(pool).slice(0, 10)`
Total questions per attempt	30	3 selected categories × 10 questions
Time limit	20 minutes	`startTimer(20 * 60)` in the Start Quiz handler
Default theme	Blue	`let selectedTheme = "blue"`
The available theme buttons and their styling are defined in `index.html` and `styles.css`. The question banks and quiz logic are in `script.js`.
Customize the project
Change the quiz duration
In `script.js`, find:
```javascript
startTimer(20 * 60);
```
The timer accepts seconds. For example, 15 minutes is `startTimer(15 * 60)` and 30 minutes is `startTimer(30 * 60)`.
Change the number of questions per category
In `generateQuizQuestions()` in `script.js`, find:
```javascript
const chosen = shuffleArray(pool).slice(0, 10);
```
Change `10` to the number of questions you want from each selected category. Remember to update the displayed quiz instructions in `index.html` so that the on-screen information matches the new total.
Add or edit questions
Open `script.js`.
Find the array for the relevant category, such as `const aptitudeQuestions = [...]` or `const pythonQuestions = [...]`.
Add a question object using the same structure:
```javascript
{
  id: 201,
  question: "Which keyword is used to declare a constant in JavaScript?",
  options: ["var", "let", "const", "static"],
  answer: 2,
  explanation: "The const keyword declares a variable that cannot be reassigned."
}
```
Use a unique `id` within that question bank. The `answer` value is a zero-based array index: `0` is the first option, `1` is the second, and so on. Keep exactly four options if you want to follow the existing question format.
Add another category
Adding a category requires coordinated changes:
Add a checkbox to the `#section-grid` in `index.html`, with a unique `value`.
Create a question array in `script.js` using the same question-object structure.
Add that array to the `sectionQuestions` object in `script.js` using the same value as the checkbox.
Add the category name to `formatSectionName()` in `script.js`.
Test category selection, quiz generation, section tabs, scoring, and answer review after making changes.
Publish with GitHub Pages
MindMeter is a static website and can be hosted using GitHub Pages without a backend.
Push the project files to a GitHub repository.
Open the repository on GitHub.
Go to Settings → Pages.
Under Build and deployment, choose Deploy from a branch.
Select the `main` branch and the `/ (root)` folder.
Select Save.
Wait for the Pages deployment to complete. The published URL will be shown in the Pages section of repository settings.
Make sure `index.html` is in the repository root. GitHub Pages is suitable for this front-end application; no server-side hosting is needed for the current feature set. GitHub Pages websites are publicly accessible on the internet, so do not publish private information, credentials, or data that should not be public. See the official GitHub Pages publishing guide for current details.
Troubleshooting
The page looks unstyled: Check that `styles.css` is in the same folder as `index.html` and that the filename uses the same capitalization.
Buttons or quiz actions do not work: Check that `script.js` is beside `index.html` and that the browser has JavaScript enabled. Open the browser developer console for any reported errors.
The logo is missing: Confirm that the file exists at `assets/logo.png` and that the folder and filename have not been changed.
The Google font does not load: Check the internet connection. The app should fall back to a standard sans-serif font.
GitHub Pages shows a 404 or directory listing: Confirm that `index.html` is at the root of the selected publishing branch and that Pages is configured to publish the `main` branch's root folder.
Notes and limitations
The question bank is bundled in `script.js`; updating the source code is how questions are added or corrected.
The app currently runs in the browser and does not include accounts, a server API, cloud synchronization, or a database.
Quiz progress and answers are held in the active page session. Refreshing or closing the page does not provide a saved attempt to resume.
Current Affairs questions are static entries in the source code and should be reviewed and updated when publishing a current version.
The repository does not include a software license. Add a suitable `LICENSE` file if you intend to specify permissions for reuse or distribution.
Contributing
For changes, create a branch, make your updates, test the quiz in a browser, and submit a pull request. Keep question IDs unique within their respective category arrays and update this README when user-facing settings or setup steps change.
