# ags-design
Design and planning documents and discussions for AGS editor and engine

Specs here go alongside feature request issues in
[adventuregamestudio/ags](https://github.com/adventuregamestudio/ags/issues). An issue
can grow long, and the current state of an idea gets lost in the replies. A spec keeps
it in one place, where people can comment on it line by line.

## When to write a spec

Specs are optional. One helps when a change:

- adds a new script type or a group of functions, or changes how existing ones work;
- changes project files, game data or saved games;
- affects several programs at once, such as the Editor and the Engine;
- is a large change to the Editor.

For anything else, including small additions, an issue is enough.

## How to add one

1. Find an issue in `ags`, or open one. That is where we discuss whether to do the
   feature at all. Search closed issues too: if the idea was turned down before, say
   what is different now.
2. Copy [specs/TEMPLATE.md](specs/TEMPLATE.md) to
   `specs/<issue number>-<short-name>.md` and fill in what applies. See
   [the spec for #1228](https://github.com/adventuregamestudio/ags-design/pull/2) for an example.
3. Open a pull request in this repository with that one file, and link the issue in
   its description.
4. Comment on the issue with a link to the pull request.

Attach images to the pull request or the issue rather than committing them here.

## Review

The pull request is for discussing how the feature should work. If that changes what
the feature is, take it back to the issue.

- **Open:** still being discussed.
- **Merged:** agreed. This takes approval from one maintainer other than the author. No
  reply doesn't count as approval. If nobody answers, ask on the issue; the pull
  request can stay open.
- **Closed:** not going ahead, with a comment saying why.

If the finished feature works differently from the spec in a way users would notice,
update the spec with another pull request.
