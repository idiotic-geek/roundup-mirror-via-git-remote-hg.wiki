I'll document how this works and potential workflows for working with this.

This arrangement assumes that this would serve as a pull-only mirror -- i.e, no additional changes/enhancements made on this repository. Instead, a fork would have all these enhancements made to it.

## Initial Setup

- Set up git-remote-hg (from https://github.com/felipec/git-remote-hg) locally
- Clone: `git clone "hg::http://hg.code.sf.net/p/roundup/code" roundup-mirror`
- Rename remotes:
  - upstream = `hg::http://hg.code.sf.net/p/roundup/code`
  - origin = `https://github.com/idiotic-geek/roundup-mirror-via-git-remote-hg`
- `git push origin`

## Synchronizing with upstream

- `git checkout master`
- `git fetch upstream master`
- (optionally) `git stash save`
- `git reset --hard upstream/master`
- `git push origin master`
