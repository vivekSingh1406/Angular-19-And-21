# Angular Commands

## 1. First-time setup

Install Node.js (version 24 LTS is a safe choice). npm comes with it.

```bash
node -v                      # check Node version
npm -v                       # check npm version
npm install -g @angular/cli  # install Angular CLI (once per computer)
ng version                   # check Angular and CLI versions
```

## 2. Create and run a project

```bash
ng new my-app      # create project (it asks a few questions)
cd my-app          # go inside the project folder
ng serve           # run at http://localhost:4200
ng serve --open    # run and open the browser
ng serve -o --port 3000   # open on another port
```

**Note:** Run `ng` project commands inside the project folder.

## 3. Stop, restart, reload

There is no `ng restart` command.

1. Press `Ctrl + C` in the terminal to stop the server.
2. Run `ng serve` again.

**Note:** Changes in `.ts`, `.html` and `.css` files reload automatically. Restart after you change `angular.json` or `tsconfig.json`, or install a package.

## 4. Get an existing project running

```bash
git clone <repository-url> # clone repository
cd <project-folder>        # go inside the project-folder
npm install                # download all packages
npm start                  # usually runs ng serve
```

## 5. Generate code (`g` = `generate`)

| What | Command | Use |
|---|---|---|
| Component | `ng g c user-list` | A part of the screen |
| Service | `ng g s user` | API calls and shared logic |
| Directive | `ng g d highlight` | Add behaviour to an element |
| Pipe | `ng g p capitalize` | Change how data is shown |
| Guard | `ng g g auth` | Protect a route |
| Interceptor | `ng g interceptor token` | Change every HTTP request or response |
| Resolver | `ng g r user` | Load data before a page opens |
| Interface | `ng g i user` | Define the shape of data |
| Class | `ng g class product` | Plain TypeScript class |
| Enum | `ng g enum role` | Fixed set of values |
| Environments | `ng g environments` | Different settings for dev and production |

### Component options

```bash
ng g c features/login        # create inside a folder
ng g c login --skip-tests    # no test file
ng g c login --inline-template --inline-style   # one .ts file
ng g c login --dry-run       # preview only, creates nothing
```

**Note:** New projects use standalone components, so you usually do not need `ng g module`. You will still see modules in older projects.

**Note:** Since Angular 20, `ng g c login` creates `login.ts` with class `Login`. Older projects use `login.component.ts` and `LoginComponent`.

## 6. Build

```bash
ng build                                  # production build (default)
ng build --configuration development      # build for debugging
ng build --watch --configuration development   # rebuild on every change
```

**Note:** Output goes to `dist/my-app/`. For a normal browser app, upload the files in `dist/my-app/browser/`. `ng build --prod` is old and no longer works.

## 7. Testing and code quality

```bash
ng test                   # run unit tests (Vitest in new projects)
ng test --no-watch        # run once
ng test --coverage        # coverage report (needs @vitest/coverage-v8)
ng add @angular-eslint/schematics   # set up lint (once)
ng lint                   # check code problems
ng e2e                    # end-to-end tests (asks you to set up a tool first)
```

**Note:** Older projects use Karma, where coverage is `ng test --code-coverage`.

## 8. Packages and updates

```bash
npm install bootstrap          # add a library
npm uninstall bootstrap        # remove a library
ng add @angular/material       # add and configure automatically
ng update                      # see what can be updated
ng update @angular/core @angular/cli   # update Angular
```

**Note:** Commit your code in Git before updating. Update one major version at a time.

## 9. When something is broken

```bash
ng cache clean          # clear the build cache
ng serve --port 4300    # if port 4200 is busy
ng help                 # list all commands
ng g c --help           # help for one command
```
