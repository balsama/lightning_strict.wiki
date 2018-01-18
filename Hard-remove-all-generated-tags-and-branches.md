Remove all tags:

```
git ls-remote --tags origin | awk '/^(.*)(\s+)(.*[a-zA-Z0-9])$/ {print ":" $2}' | xargs git push origin
```

Remove `8.x-*` branches:

```
git branch -r | awk -F/ '/\/8\.x/{print $2}' | xargs -I {} git push origin :{}
```
