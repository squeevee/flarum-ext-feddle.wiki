Not a proper roadmap, but some notes on where to go from here

# Pre-Alpha

- Get Mastodon to recognize one of our user Actors. Recognize one of Mastodon's. (Of all the Fediverse, we're gonna support Mastodon first)
- After that we work on reading outboxes, then posting to inboxes.
- Somewhere early on we'll want to get WebFinger working.

After that we can begin a roadmap and create a formal set of requirements for Alpha release.

One of those requirements will be proper installation instructions.

# Pre-Beta

At some point prior to Beta, I'll want to make a PR with Flarum to update Symfony components to v4.2 for compatibility with ActivityPub-PHP (currently using composer package version aliases to kludge it together... it seems to work okay)

I also anticipate before Beta we'll want to be able to modify Flarum's frontend controller and make use of HTTP content-type negotiation. This will allow us to use Flarum's native frontend routes for users, posts, etc as the id's of the corresponding ActivityPub objects. This seems to be good form. Currently I believe this is impossible to do cleanly in Flarum, so there will be a PR for that too.

-Ellie