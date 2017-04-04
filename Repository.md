The repository contains the scripts for applications, engines, verbs etc.

There are several possible repository types which can be set in the [properties](https://github.com/PlayOnLinux/POL-POM-5/wiki/Properties):
- Java classpath
- Git
- local directory

When multiple repositories are specified and a script is available in more than one repository, the first entry in the list will be selected (i.e. repository hierarchy is from left to right).

### Git
The git repository is cloned to a folder in `application.user.cache` on first access. Later on, this folder is updated via `git pull` (every time you start Phoenicis).