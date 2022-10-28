# Setup
<img width="854" alt="Screenshot 2022-10-25 at 17 40 14" src="https://user-images.githubusercontent.com/91013628/197819274-b2e318ba-9039-4de1-8296-6673a09d08e9.png">



# Core branches
* **dev**: same as from upstream. Do not commit or merge directly to this branch -> easier to keep up to date with upstream
* **mdev**: Merge branch in this repo. Contains the latest stuff combined/merged together. Do not commit to or branche from this branch, only merge -> [merge with care!](#Merge)

# Feature branches
* Only use for new features. Branch from dev if intended to merge in upstream, otherwise branch from mdev

# New branches
* 'always' create from dev, 'never' merge back to dev but to mdev instead -> makes it possible to create pull requests to upstream

# Merge
* Merge with care: add a commit that will create a conflict. Merge (with conflicts). Resolve conflicts. Unstage all files so you see the differences. Undo changes you do not want in (most often conflicts but can be others too) and stage files. Do that with each file one-by-one. Commit. Undo if you doubt else push to remote.

# Coding standards
* Keep using WLEDSR in comments so our changes can be found back
* Update date in wled.h
* update version in package.json (and package-lock.json?): v0.14.0.1.1 = vACRelease.ACDev.MModDev:
   - if AC releases a new version ACDev and MModDev will be 0 e.g. v0.14.1.0.0
   - if we merge AC in mdev ACDev build number will increase and MModBuild will be 0 e.g. v0.14.0.2.0
   - if we make a new commit MModDev will increase e.g. v0.14.1.2
