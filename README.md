# Calendar App

A small single-page calendar and event reminder built with **AngularJS** and **Angular Material**. Pick a date, add an event with a time, and the app keeps track of what's coming up next.

## Features

- **Date picker calendar**: choose any date with Angular Material's `md-calendar`
- **Add events** with a name and a time for the selected date
- **View, edit and delete** events from the event list
- **Next event banner**: shows the next upcoming event, with its date and time in 12-hour AM/PM format
- **Automatic status**: every 3 seconds the app re-checks each event and marks it *Valid* (upcoming) or *Expired* (past), then updates the next-event banner

Events are kept in memory in the browser, so they reset when the page reloads.

## Tech

- AngularJS 1.7 (controller, `ng-model`, `ng-repeat`, `$interval`)
- Angular Material (calendar component)
- Bootstrap for layout and cards
- Project scaffold from [angular-seed](https://github.com/angular/angular-seed) (Karma + Jasmine unit tests, Protractor e2e config)

## Run it locally

You need [Node.js](https://nodejs.org/) and npm.

```bash
npm install
npm start
```

Then open http://localhost:8000/index.html.

## Project structure

```
app/
  index.html   calendar page, event form, event list and the AngularJS controller
  app.css      styles
  images/      background image
e2e-tests/     Protractor end-to-end test config (from angular-seed)
karma.conf.js  unit test runner config (from angular-seed)
```

## Licence
MIT. The project scaffold is from angular-seed (MIT).
