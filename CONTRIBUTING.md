# Contributing

Thank you for helping. This is a small app that a family uses every day, so changes should be
easy to read, easy to check and safe for the data people already have on their phones.

## Set up

Requirements: Node.js 20 or newer.

```bash
npm install
npm run dev        # http://localhost:3000
```

Before you open a pull request:

```bash
npm test
npm run lint
npm run build
```

## Rules for changes

- **Never include real household data.** No backups, weigh-ins, screenshots with real names or
  exported JSON in issues, pull requests, tests or commits. Use invented people.
- **Numbers come from the engine.** Nutrition figures are calculated in `src/engine/` only. Screens
  show them and do not calculate their own.
- **Name the source.** A new or changed nutrition value needs its source (USDA FoodData Central,
  EFSA Dietary Reference Values, or the product label) in the code or the pull request.
- **Be careful with children and medical conditions.** Changes to targets for minors, pregnancy or
  illness need a cited guideline.
- **Keep saved data working.** People have months of entries in their browser. A change to the
  saved format needs a migration and a test that reads the old format.
- **No tracking, no outside requests.** The app works without an account or a server.
- **Greek first.** Every visible text needs Greek and English.

## Pull requests

Keep one topic per pull request. Say what was wrong, what changed and how you checked it. For a
visible change, add a picture at phone width (390 px) made with invented data.

## Reporting a problem

Open an issue with the steps, the browser and the device. Leave out personal data. For a security
problem, do not open a public issue; contact the owner through the GitHub profile.
