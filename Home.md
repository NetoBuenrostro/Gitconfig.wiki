#Welcome to the Gitconfig wiki!

## git nbs
This function let you create a new branch with a name with spaces in the middle

Example:
```shell
git nbs "292-Create new function nbs"
```

It will create the new branch based on the current one with a name like:
```
"292-Create_new_function_nbs"
```

Or you can create a new branch based on a different one

Example:
```shell
git nbs "292-Create new function nbs" master
```