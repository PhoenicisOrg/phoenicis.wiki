The repository contains the scripts for applications, engines, verbs etc.

There are several possible repository types which can be set in the [properties](https://github.com/PlayOnLinux/POL-POM-5/wiki/Properties):
- Java classpath
- Git
- local directory

When multiple repositories are specified and a script is available in more than one repository, the first entry in the list will be selected (i.e. repository hierarchy is from left to right).

### Java classpath
A POL 5 Java classpath repository is a repository contained inside the Java classpath of POL 5.

To add a repository contained inside the Java classpath, the user needs to add 
```
classpath://<classpath to repository>
```
as the URI to the the repository.
Inside this URI `<classpath to repository>` needs to be substituted by the correct path to the repository folder inside the classpath.

An example for a Java classpath repository would be:
```
classpath:///org/phoenicis/repository
```

### Git
A POL 5 Git repository is a repository, which is located inside a Git repository, which can be found on GitHub for example.

To add a Git repository to POL 5, the user needs to add
```
git+<path to git repository>
```
as the URI to the the repository, where `<path to git repository>` needs to be substituted by an URL leading to the wanted git repository.

An example for a Git repository would be:
```
git+https://github.com/PlayOnLinux/Scripts
```

The git repository is cloned to a folder in `application.user.cache` on first access. Later on, this folder is updated via `git pull` (every time you start Phoenicis).

### Local directory
Another type of POL 5 repository is a local repository.
A local repository is located in a directory on the computer of the user.

To add a local repository to POL 5, the user needs to add
```
file://<path to local directory>
```
as the URI to the the repository, where `<path to local directory>` describes the path to the local directory of the user inside which the repository is located.

An examples for a local repository would be:
```
file:///home/marc/POL-5-repository
```