Packages in CookieOS are files consisting some files performing a task. Repository is a group of packages on source server.
# Repositories automatically included
Automatically included [cosbaserepo](), [cosbasewsl](), [cossore]().
# Include or remove repository
List of repositories is stored in [lpirps]() file. To add repository to it, [execute]():
```batch
lpi-repo-add "https://example.com/myRepo/"
```
Or you can remove repository:
```batch
lpi-repo-del "https://example.com/myOldRepo/"
```