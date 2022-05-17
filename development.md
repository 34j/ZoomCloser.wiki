# Development
## Collecting Licenses
1. Open PowerShell
2. `dotnet tool install --global dotnet-project-licenses`
3. `dotnet-project-licenses -i ZoomCloser -u -m`
4. fill blanks of licenses.md
5. copy it when you build the project.
## Translating Readme
1. Edit readme.ja.md since the project author speaks Japanese.
2. readme.yml will do the following when you `git push origin main`:
> 1. copy it to readme.md
> 2. use [dephraiim/translate-readme](github.com/dephraiim/translate-readme) to translate readme.md into English, write it down to readme.en.md.
> 3. copy translated readme.en.md to readme.md
