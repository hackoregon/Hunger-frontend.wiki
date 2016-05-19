# Collaborating

## Communication

- Slack, via invite (just ask) - fonts and design assets are on Google Drive, linked on here.
- Google Drive
- [waffle.io](https://waffle.io/hackoregon/Hunger) - issue tracker

## Running locally

As of 2016-5-19, the base branch is `develop`, so that's the branch you should clone and make pull requests on. Assuming you have node/npm installed:

```bash
 git clone [repo]
 cd Hunger-frontend
 npm install
```

`npm run start` currently runs webpack-dev-server which compiles the Javascript and loads styles and fonts. **The build will fail at this point** because fonts source files are not included in the repository. You can find them in our Slack channel, along with all other design assets (just ask for an invite). Put the font files referenced in 'Darwin.css' and 'TTChocolates.css' into `src/styles/fonts`. Just to be clear, **please do not commit these font source files.** They should be included in the `.gitignore` for that reason.

Alternatively, you can run it will fallback fonts by going into `src/components/App/App.js` and commenting out the lines that require/import 'Darwin.css' and 'TTChocolates.css'.

## Workflow

As noted above, the base branch is `develop`.

**Git workflow cheatsheet**:

1. `git clone [repo]` (if you haven't already) or `git pull origin develop` - always pull before you start working
2. `git checkout -b [issue#]-[feature name or bug] develop` - will create a branch based off the working develop branch (see [waffle.io tips](#waffleio-tips) below)
3. `git status` - track this often since we're working on same remote
4. `git add [file]` or `git add .` for all
5. `git commit -m [description of what you did]` - if you add a keyword like "closes" and the issue number, waffle will move the card to "done"
6. `git push -u origin [issue#]-feature` - will also move the card in on waffle to "in progress"
7.  Submit a new pull request via GitHub
8.  `git branch -d [issue#]-feature` - Once your feature is merged you can delete your branch like so 

### waffle.io tips

**Closing Issues via Commits**

>Just put the issue number at the beginning of the branch name with a '-' or '_' behind it or anywhere else in the branch name with a '#' in front of it. Including a keyword and the issue # in your commit message will close that issue once it is merged into your default branch. This will automatically move the issue to the Done column on your Waffle board.

**keywords**:
  
- close, closes, closed
- fix, fixes, fixed
- resolve, resolves, resolved

**examples**:
  
same repo: `git commit -m "closes #104"`

other repo: `git commit -m "closes username/repo#104"`

> Pull Requests are issues too, merging a Pull Request will close it.

Here are some example branch names:
```
123-fix-bug
bug-fix#123
bug-fix-username/repo#123  (issue in another repo)
```
