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
# Install program from file
To install a program, you will need an [exe installer]() or [cosp file]() of an application. If you have exe file downloaded, execute this:
```batch
lpi-pkg-inst "file:///C:/Users/cookie/Downloads/myApp.cosp"
```
> It is always better to **install from cosp files or repositories** because if not, it will be wrongly accessed by [base]() or lpi utitly.
# Install program from network
To install a program, run `lpi-pkg` and specify package name:
```batch
lpi-pkg-inst "myPackage"
```
# Uninstall a program installed using cosp file or repository
```batch
lpi-pkg-uins "myPackage"
```