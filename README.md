# Git is a Media Player

An interactive, single-page explainer of git built on one mental model: your repository is a film. Every commit is a frame holding a photo of the entire project, and HEAD is the playhead you scrub backwards and forwards through time. You're the time-travelling director of your own project.

**Live site: https://nbarrett.github.io/git-is-a-media-player/**

## What's on the page

- **A draggable commit timeline** - scrub the playhead across nine commits and watch the whole-project snapshot and the per-commit changes (files added, edited and deleted, one or many) update as you go
- **Deck 1: Playback and scrubbing** - commit ("that's a take - print it"), HEAD, reset (soft vs hard as "cut the reel or not"), checkout, revert, cherry-pick as a stop-motion splice
- **The safety net** - why scrubbing back never burns the frames: jot the commit id on the back of a fag packet, or let `git reflog` (the editing-room security camera) find it for you. The reason you can experiment without fear
- **Deck 2: The editing suite** - branches as alternate cuts, merge as a splice, rebase as a re-shoot, squash as baking scrappy takes into one clean frame, stash, amend, tag
- **Deck 3: The studio archive** - clone, fetch, pull, push as opening night at the cinema, fork, log
- **Deck 4: Continuity and conflicts** - why nearby cherry-picks splice cleanly and long-distance ones cause continuity errors, with the real `<<<<<<<` markers drawn as two takes on the editing bench
- **The slate** - the commit message as the clapperboard clipped to each take, not programme notes for the audience
- **Where the analogy tears** - the three honest seams, so the model never quietly lies to you

## How it's built

One self-contained `index.html`. No build step, no dependencies, no fonts fetched, no tracking.

A companion page, [Bridge: A Small Start](https://nbarrett.github.io/bridge-a-small-start/), teaches bridge the same way: start from a mental model the learner already holds and extend it, rather than starting from jargon.
