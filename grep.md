Pass multiple directory paths directly at the end of your grep -r command:

## Bash

grep -r "pattern" dir1 dir2 dir3

Use code with caution.

## Common Variations

* **Filter by file type or name:** Add --include (for example, grep -r --include="*.log" "ERROR" /var/log/nginx /var/log/apache2).
* **Skip specific subdirectories:** Add --exclude-dir (for example, grep -r --exclude-dir="node_modules" "import" src tests).
* **Show line numbers and matching filenames:** Combine flags like -rn (line numbers) or -rl (filenames only).
* **Search only directories listed in a file:** Use command substitution with xargs or cat, such as grep -r "pattern" $(cat dirs.txt).

If you share the directory paths, search pattern, or file types you want to match, I can write the exact grep command for you.
