```sh
git clone https://github.com/0xd4d/dnSpy.git
cd dnSpy
git submodule update --init --recursive
```

Don't forget to run the `submodule` command again after pulling in the latest updates:

```sh
git pull
git submodule update --init --recursive
```

Use VS2015 or later to compile it. You can also use [Microsoft Build Tools 2015](https://www.microsoft.com/en-us/download/details.aspx?id=48159) to build the solution.