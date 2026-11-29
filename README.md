# MindMeter

A lightweight browser-based quiz application for testing general knowledge, aptitude, English, science, and programming skills through customizable multi-category quizzes.

## Highlights

- Eight quiz categories: Current Affairs, English, General Science, General Aptitude, Python, Java, C, and Web Development (HTML/CSS/JavaScript).
- Select any three categories to create a mixed-subject quiz.
- 30 questions per attempt, with 10 randomly selected questions from each chosen category.
- 20-minute countdown timer with automatic submission when time runs out.
- Question navigation using Previous, Next, section tabs, and the numbered question palette.
- Clear a selected response or mark a question for review and return to it later.
- Question palette distinguishes answered, marked-for-review, and unanswered questions.
- Category-wise percentage results and a detailed answer review with correct answers and explanations.
- Five visual themes: Blue Ocean, Purple Sunset, Emerald Green, Orange Sunrise, and Gray Elegance.
- Responsive layout for different screen sizes.

## Default access

No account, login, or registration is required. Open the application in a modern web browser and start selecting quiz categories.

## Preloaded quiz bank

The question bank is included in `script.js` and contains eight categories:

- Current Affairs
- English
- General Science
- General Aptitude
- Programming in Python
- Programming in Java
- Programming in C
- Web Development (HTML/CSS/JavaScript)

Choose exactly three categories before starting. MindMeter selects 10 shuffled questions from each selected category to create a 30-question quiz.

## Run locally

No package installation or build step is required.

1. Download or extract the project folder.
2. Keep `index.html`, `script.js`, and `styles.css` together in the project root.
3. Keep the logo at `assets/logo.png`.
4. Open `index.html` in a modern web browser.

You can also run it through a local web server. From the project folder, run:

```bash
python -m http.server 8000
```

On Windows, `py -m http.server 8000` may be used. Then open `http://localhost:8000` in your browser. Stop the server with `Ctrl + C`.

## Quiz settings and progress

The current quiz settings are defined in `script.js` and the theme buttons are defined in `index.html`:

- **Categories per quiz:** 3
- **Questions per selected category:** 10
- **Total questions:** 30
- **Time limit:** 20 minutes
- **Default theme:** Blue Ocean
- **Available themes:** Blue Ocean, Purple Sunset, Emerald Green, Orange Sunrise, and Gray Elegance

Quiz answers, navigation, and review markings are held in the active page session. The application does not currently save attempts between page refreshes or browser sessions. It has no backend, database, account system, or cloud synchronization.

## Question bank maintenance

Question banks and quiz-generation logic are maintained in `script.js`. To add or edit a question, find the array for its category and follow the existing question format:

```javascript
{
  id: 201,
  question: "Which keyword declares a constant in JavaScript?",
  options: ["var", "let", "const", "static"],
  answer: 2,
  explanation: "The const keyword declares a variable that cannot be reassigned."
}
```

Use a unique `id` within the category. The `answer` value is a zero-based option index: `0` is the first option, `1` is the second, and so on. Keep the question object fields consistent with the existing entries.

To change the quiz duration, update `startTimer(20 * 60)` in the quiz-start handler in `script.js`. The timer value is in seconds. To change the number of questions selected from each category, update `.slice(0, 10)` in `generateQuizQuestions()` and make sure the on-screen quiz instructions remain consistent. Adding a new category also requires updating the category selection in `index.html`, the `sectionQuestions` map, and `formatSectionName()` in `script.js`.

## Deployment note

MindMeter is a static front-end application and can be published with GitHub Pages. Push the project to a GitHub repository, then open **Settings → Pages**. Under **Build and deployment**, choose **Deploy from a branch**, select the `main` branch and the `/ (root)` folder, and save. Keep `index.html` in the repository root; GitHub Pages will use it as the site entry page.

No server, database, environment variables, or build configuration is required. The Montserrat font is requested from Google Fonts; a sans-serif fallback is used if it cannot be loaded. Current Affairs questions are stored locally in the source code, so review and update them when publishing a refreshed version. A published GitHub Pages site is publicly accessible, so do not include private information in the repository.
