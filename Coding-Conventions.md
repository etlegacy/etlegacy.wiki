## End of lines

Unix style EOL is used across the whole project.
Refer to [[How to commit Your Code]] to avoid mixing Windows and Unix style EOL.

## Uncrustify

To maintain a consistent coding style and prevent ugly commit diffs each developer should use [uncrustify](http://uncrustify.sourceforge.net) which reformats the code to a standard defined in `uncrustify.cfg`.

> There are slight changes to how uncrustify formats code in between uncrustify software versions,
so we all have to use the same version of uncrustify to achieve a consistent source code format.
Current used uncrustify version is **0.78.1**, which matches the version of the GitHub runner Ubuntu 26.04 LTS.

We reformat only our own code, so any 3rd party code is excluded.

### single file

> uncrustify --no-backup -c uncrustify.cfg src/folder/file.c

### whole source

On Windows:

> easybuild.bat crust

On Mac or Linux:

> easybuild.sh crust

### git pre-commit hook

Git can execute scripts before doing the actual commit. This pre-commit script can be saved as `.git/hooks/pre-commit` and will check all modified files. If there are crustified files, it will uncrustify them before commit.

```
#!/bin/bash
#
# Auto-format staged C/C++ files before committing
# Save this file as .git/hooks/pre-commit and make it executable with 'chmod +x'
#

files=$(git diff --cached --name-only --diff-filter=ACM |
		grep -E '\.(c|h|cpp)$' |
		grep -vE '^(libs|vendor)/')

[ -z "$files" ] && exit 0

if ! command -v uncrustify >/dev/null 2>&1; then
	echo "pre-commit: uncrustify not found, skipping format check" >&2
	exit 0
fi

echo "pre-commit: running uncrustify on:"
echo "$files"

printf '%s\n' "$files" | xargs -d'\n' uncrustify -c uncrustify.cfg --no-backup || {
	echo "pre-commit: uncrustify failed, commit aborted" >&2
	exit 1
}

# re-stage files that uncrustify rewrote
printf '%s\n' "$files" | xargs -d'\n' git add --
```