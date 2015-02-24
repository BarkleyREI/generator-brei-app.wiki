# Welcome to the generator-brei-app wiki!

## Contributing

Fork the repo to your own Github account, make your changes there, and send a pull request.

### Pull Requests

Anyone can approve a pull request. It is suggested that you get someone else to approve your own pull requests, but if nobody obliges after 24 hours, feel free to approve it yourself. 

Just review the contribution, checking for obvious errors or room for improvement. If it seems fine, approve it!

### Milestones

The most current milestone should have a branch. If it doesn't, check with Ian to make sure it is created correctly.

Fork this branch or master, but merge all changes back into this branch via pull requests.

See the next section on versioning for help on incrementing the generator version when fixing issues.

## Versioning

Create milestones for groups of features. Group features together in ways that make sense. You can move stuff around if you are working on a couple of tickets and want to include or exclude certain features in a release.

When you fix an issue, increment a patch version (0.0.x)

When a milestone is complete, increment a minor version (0.x.0)

A major version (x.0.0) is incremented when a significant portion of the actual generator is rewritten, not just the app/ directory.

## Publishing to NPM

To publish to NPM, check out the repo from the BarkleyREI account, CD to the directory in terminal (or other program), and do "npm publish".

Make sure that the version number in package.json has been incremented.

## Tagging

To tag a release in Git, check out the repo from the BarkleyREI account, CD to the directory in terminal, and do the following commands:

    git tag -a '1.1.0' -m 'Release 1.1.0'
    
    git push origin --tags