# uBlock Origin

Custom filters and settings backups for uBlock Origin (uBO) and uBlock Origin Lite (uBOL).

## What's here

| File | Purpose |
|------|---------|
| `filters.txt` | My custom filters, shared by uBO and uBOL |
| `ubo-backup.txt` | Full uBO settings backup *(not added yet)* |
| `ubol-backup.json` | Full uBOL settings backup *(not added yet)* |

## How it works

`filters.txt` is the master copy of my filters. Both extensions subscribe to it
as an external filter list using its raw URL:

```
https://raw.githubusercontent.com/Adrenalined/dotfiles/main/ublock-origin/filters.txt
```

The `! Expires: 1 day` header asks uBO to check for updates daily. uBOL may
refresh on a different schedule, so check it picked up changes after a push.

The backup files cover everything else (settings, enabled lists, trusted sites).
The two extensions use different backup formats, so each has its own file.

## Setup on a new PC

**uBO:** Dashboard → Settings → *Restore from file* → pick `ubo-backup.txt`.
The backup already includes the `filters.txt` subscription

**uBOL:** Dashboard → Settings → restore from `ubol-backup.json`, or subscribe
to the raw URL above in the Filter lists pane

## Adding a new filter

1. Make the filter in uBO (element picker or *My filters*) and confirm it works
2. Move the rule into `filters.txt` under a comment naming the site and what it hides
3. Delete it from *My filters* so there's only one copy
4. Commit and push, then force an update of the list in the dashboard to test

## Updating the backups

uBO: Dashboard → Settings → *Back up to file*, save over `ubo-backup.txt`, commit
uBOL: same idea from its Settings pane, save over `ubol-backup.json`

## Notes

- Keep rules cosmetic (`##`) when possible. uBOL can't use every rule type uBO supports, so a uBO-only rule may need its own file later.
- This repo is public and so is `filters.txt`. Don't put anything personal in it.