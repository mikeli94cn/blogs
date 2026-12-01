Pass multiple directory paths directly at the end of your grep -r command:
bash
grep -r "pattern" dir1 dir2 dir3
Use code with caution.

Common Variations

• Filter by file type or name: Add --include (for example, grep -r --include="*.log" "ERROR" /var/log/nginx /var/log/apache2).
• Skip specific subdirectories: Add --exclude-dir (for example, grep -r --exclude-dir="node_modules" "import" src tests).
• Show line numbers and matching filenames: Combine flags like -rn (line numbers) or -rl (filenames only).
• Search only directories listed in a file: Use command substitution with xargs or cat, such as grep -r "pattern" $(cat dirs.txt). [1] (https://stackoverflow.com/questions/33799086/how-to-grep-specific-name-in-subfolders-in-linux), [2] (https://www.youtube.com/watch?v=GgU9wlAV3uc&t=460), [3] (https://linuxize.com/post/grep-exclude/), [4] (https://medium.com/@thapavishal117/linux-search-commands-find-locate-and-grep-c18d04600c42), [5] (https://community.unix.com/t/grep-list-of-directories/297542)
If you share the directory paths, search pattern, or file types you want to match, I can write the exact grep command for you.
