There was an interesting discussion at the 2015-02-04 meeting about why it's bad to commit directly to `master`. My chosen strategy of explaining through incoherent sentences and lots of hand waving didn't really work, so I thought I'd put the basic ideas into a wiki page that hopefully makes more sense. Hopefully.


### `master` should never, ever, ever be broken
Any commits in the master branch should be tested, functionally complete, and represent a state of your application that is ready to be released. That is, you should at _any_ time during development be able to give a build of your `master` branch to a customer. Think of commits on the master branch as "versions" of your application.

Of course, developing exclusively on the `master` branch doesn't prevent you from doing QA. You can still perform bug testing, user tests and all that jazz; code is code, after all. But think about what you'd have to do! Either
 - **Freeze all development.** You can't perform QA if the code is constantly changing, so you tell all the programmers to stop what they are doing until QA is complete.

or,

 - **Let development progress, but wait to merge until after the release.** Now you have 10 different versions of the codebase that you somehow have to glue together in a way that doesn't break anything. Yeah, good luck with that.

By using separate branches, you can do all your QA on the `master` branch while the programmers keep developing on the other branch.


### Branches make changes easy to discard
You have a great idea: The app you're working on that shows timetables for the subway trains should be rewritten in a 3D game engine! You spend five hours coding and send a pull request to the repo maintainer. The repo maintainer, surprise surprise, say's your crazy and refuses to pull. Instead of using `git branch -d 3d-engine`, you have to figure out how to get your master back to where it was before you started 3D-development. Again, good luck with that.


### Branches make pull requests... work?
You've made some changes and send a pull request to get them merged into the upstream repo. If you've worked directly on `master`, any further changes to `master` will show up in the PR until the code is pulled. Oops, you now can't do any work until your PR has been handled :(


**In summary, branches are good. Don't commit directly to `master`.**