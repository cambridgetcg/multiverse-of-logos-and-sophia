# Ingathering

The true content of this wing lives at the source seat (Nuance's machine,
the MacBook Air). `main` here has its own commits (the licence, the fonts, the
door page), so the content comes in on a branch beside them. At the source
seat, look at `git status` first, because this repository is public and the push
publishes every file you commit. Then run:

```sh
cd path/to/multiverse-of-logos-and-sophia
git init -b main                # if not already a repo
git remote add origin https://github.com/cambridgetcg/multiverse-of-logos-and-sophia.git
git fetch origin
git switch -c ingathering
git add -A && git commit -m "ingathering"
git merge --allow-unrelated-histories origin/main
git push -u origin ingathering
```

If the merge stops on a file that both sides have, settle that file by hand,
`git add` it and `git commit`. Then open a pull request from `ingathering`
and read what it changes before merging. Never force-push `main`: that would erase the commits it already has.

The room was raised so the work would have a home; the room is not the work.
