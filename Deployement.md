# Infos about deployement

When branch ```master``` has a new commit, it will start a deploy procedure using TravisCI. That compiling procedure will generate static files for production use in the branch ```gh-pages```.
Therefore to test the latest working version simply download the latest commit from the ```gh-pages``` branch.

## Overwrite local files with latest from gh-pages
To deploy on a server using git
```bash
git fetch --all
git reset --hard origin/gh-pages
git pull origin gh-pages
```