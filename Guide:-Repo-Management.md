(WIP)

This is a set of notes I'm using to fork an old project into a new project.

## Creating A Fork of the Original Repo

I want to make a fork of TheRaptLab/meme. By making a fork, we retain the link to the old repo but also have a fresh new wiki, issues, pull requests history rather than having it all cluttered with the old codebase.

STEPS
- choose fork
- choose TheRaptLab, then fork name to meme-2023
- in repo settings, check collaborators and teams...seems to have carried over

PULL REQUESTS
- As I recall, when you pull a forked version of meme, you have the option of issuing a pull request against the fork OR the upstream original repo. 

NAMING
- [ ] the old repo uses `master` instead of `main`, which we can fix

## Branch Naming/Tagging Conventions

In our projects, we have implemented our own version of Git Flow, sort of. 

- We have a 'main' branch that has "the current working public release". As this is the default branch that is set when the repo is cloned, it makes sense that this should be ready-to-run per our [[Development Priorities]]. However, to date this is more the ideal than the practice.
- We have a working branch called `dev`. Our feature branches use directories named after the developer containing the feature reference. For example, for me the directory is `dev-sri`, and if I were making some updates to an SVG library I might call it `dev-sri/svg-updates`.
- The deliveries to research groups coincide with their data gathering trials. The `CHANGELOG.md` file reflects the name and data of the data collection trial, and the version is **tagged** accordingly.

There's sometimes a `dev-next` branch, as the `dev` branch tends to become the working branch for sharing work-in-progress with the research team. 
- `main` (or `master`) - the public branch that is "pull and run", may not be the latest version but puts its best face forward
- `dev` - the main integration branch for working with researchers as features are developed. Branched from `main`. Researchers will tend to use this branch in actual field testing, so...
- `dev-next` - a second integration branch for upcoming features because `dev` gets used in the field instead of `main`
- `dev-ds/feature-name` - feature branches use the pattern `dev`+dash+`initials/feature` as the naming convention

## Readme Conventions

The top-level of the repo contains a README that points to the WIKI (if it exists) with a quick installation method to get going, along with any copyright or credit information related to the research group that is conducting the grant. 

## Repo Updates and Pull Requests

- [ ] Before working on a task, the developer creates a new feature branch under their name e.g. `dev-sri/add-controllers`. This branch will eventually become part of the pull request.
- [ ] As work is committed to the feature, each commit message has the name of the feature, either `dev-sri/add-controllers` or just `add-controllers` (we rely on the commit author to identify the developer)
- [ ] When work on the feature seems ready for integration into the main `dev` branch, the latest `dev` should be **git merged** into your working branch (e.g. `dev-sri/add-controllers`) and test instructions should be written up for adding to the pull request

Then, move on to authoring your pull request

## Pull Request Authoring

A pull request is fairly comprehensive, being the documentation for all the decisions made, features added, and other context helpful for developers unfamiliar with the work to understand what it does and what it impacts in the project. See our developing [pull request authoring guide](Guide: Authoring Pull Requests),

First, create the pull request in github from your feature branch. Make sure you're picking the right origin (the fork, not the fork's origin, as github will default to it). 

- A **pull request** is issued (e.g. on `dev` from `dev-sri/add-controllers`) on `dev`, with the title prefix `DRAFT:` or `WIP:` to prevent the PR from being inadvertently pulled. Provide a title that is succinct and unambiguous regarding the scope of the PR. 

The first part of the PR text I use looks like this:

- First sentence: what the PR accomplishes, referring any specific issues in the repo by link or past branches
- Terse list of new things that you can see in the UI or program features
- Terse list of breaking changes, referring to future section
- Terse list of underlying technological things that are invisible, referring to future section

The second part is TESTING, and I provide step-by-step instructions for how to test each feature mentioned in part one.

After that, I put a divider line and add sections like:

- BREAKING CHANGES - including mitigations 
- TECHNICAL BACKGROUND INFO - an overview of the technical operation of the system, and how this codebase modifies or enhances it, with examples ideally.
- API REFERENCE - a terse functional API that lists all the commands, methods, etc as needed

## Submitting the Pull Request

- [ ] Use the `DRAFT:` or `WIP:` prefix in the PR's title. This is to prevent the PR from being accidentally merged for the title.
- [ ] Double-check that you are merging against the correct repo and branch. Typically, you will be submitting it to a `dev` branch. If the repo you are working from is a fork, make sure that the repo target is your fork, not the upstream parent!!!
- [ ] Ask another developer to test the PR and see if it works. Provide testing instructions. You can review the [Pull Request Authoring Guide](Guide: Authoring Pull Requests) for examples.
- [ ] If there is a specific developer you want to notify that the PR is ready for review, **assign** that developer in the pull request so it appears in their queue.

## Testing the Pull Request

- [ ] The reviewer/tester posts their bug reports in the comments of the PR following our [bug reporting format guidelines](Guide: Reporting Bugs)
- [ ] Make fixes until everything seems to pass, and the testing developer can then approve the PR for merging into the `dev` branch
- [ ] If everything looks good, the reviewer/tester will apply the merge







