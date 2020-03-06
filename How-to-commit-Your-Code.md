If you want to contribute to this project regularly, simple visit our [Discord](https://discord.gg/UBAZFys) or [IRC FreeNode@etlegacy](http://webchat.freenode.net/?channels=#etlegacy) and let us know. We are always open to new contributors.

## Send us your pull request

* Get an account on GitHub.
* Fork the [ET:Legacy](https://github.com/etlegacy/etlegacy) repository.
* Do your changes and simply send us a [pull request](https://help.github.com/en/github/collaborating-with-issues-and-pull-requests/about-pull-requests). 

## Configure git to deal with lines ending

Refer to [Dealing with line endings](https://help.github.com/en/github/using-git/configuring-git-to-handle-line-endings)  to configure git for your platform.

On Windows

> $ git config --global core.autocrlf true

On Mac and Linux

> $ git config --global core.autocrlf input

## Before you do 'git commit'

Unless you are about to commit a big change in the code use `git pull --rebase` to update your local repo. In that way there won't be an unnecessary 'merge' commit when you do `git push`.

To maintain a consistent coding style and prevent ugly commit diffs each developer should use [uncrustify](http://uncrustify.sourceforge.net) which reformats the code to a standard defined in `uncrustify.cfg`.

> There are slight changes to how uncrustify formats code in between uncrustify software versions,
so we all have to use the same git revision of uncrustify to achieve a consistent source code format.
Current used uncrustify version is *f91f1aa05b1f0f935fccebe50def5136a052f805*.

We reformat only our own code, so any 3rd party code is excluded.

### single file

> uncrustify --no-backup -c uncrustify.cfg src/folder/file.c

### whole source

On Windows:

> easybuild.bat crust

On Mac or Linux:

> easybuild.sh crust

### git pre-commit hook

Git can execute scripts before doing the actual commit. This pre-commit script can be saved as .git/hooks/pre-commit and will check all modified files if they can be uncrustified.

If there are crustified files, it will issue a warning and abort the commit.

```
#!/bin/bash
#
# Save this file as .git/hooks/pre-commit
#

# Redirect output to stderr.
exec 1>&2

RET=0

changed_files=$(git diff --cached --name-only)
crustified_files=""

for file in $changed_files;
do
    # compare uncrustified file with original
    uncrustify -q -c uncrustify.cfg -f $file | cmp --quiet $file -
    if [[ $? = 1 ]];
    then
	crustified_files+=" $file"
	RET=1
    fi
done

if [[ $RET = 1 ]];
then
    echo "Commit aborted because code is crustified."
    echo "Please run  'uncrustify --no-backup -c uncrustify.cfg $crustified_files'  before commiting."
    echo "To ignore this check run 'git commit --no-verify'."
fi

exit $RET
```

## Using Git

### Pulling existing code

Before pushing, pulling code should be done, and ideally with rebasing:

> $ git pull --rebase

### Merging code

Patches from other developers should be merged automatically using Github's pull requests. If that is not possible, make sure to add `--author "First Last <email@example.com>"` flag. Only if you are using a small part of other developer's code or the developer does not have a Github account, add "patch by ..." to the commit message.

### How to write a commit message

Example:

> client: changed xyz, fixes #111

### Commit category

The first word in a commit message defines its category in our automatically generated changelog.

Main categories:
* *client* - committed code affects only the client part
* *server* - committed code affects only the server part
* *mod* - committed code affects only the mod code
  * *ui*
  * *cgame*
  * *game*
* *general* - committed code affects both
* *misc* - committed code is non-specific, e.g. code clean ups, documentation, ...

### Referencing commits

The last part of a commit message consists of a hash with a number linking the commit to the issue in the bugtracker.

Using keywords *fixes* and *closes* before the hash number will automatically close the issue in the bugtracker.

For example, for issue `#1234`:
* Referencing: `refs #1234` or simply `#1234`
* Fixing: `fixes #1234` or `closes #1234`

## Release tag

For release tag, the following formats are used:
* Release
  * v%i.%i
  * v2.71
* Patch level
  * v%i.%i.%i
  * v2.71.1