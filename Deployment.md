To execute the application, all you really need to do is double click the JAR file in the releases.

However, for the best user experience, it should be set up a bit manually (for now).

## Windows XP

1. Place the JAR is an "authoritative" directory
2. Create a Windows shortcut. Set it so that the "starting directory" is the same as the directory that the JAR is in. This is important because the JAR assumes that the `config.json` file is in the current directory.
3. Run the application to generate the `config.json`. Tweak it to have the source/directory folders. Directories should be absolute paths and forward slashes should be used instead of backslashes.
4. Run your the `config.json` through a [linter](https://www.google.com/#q=jsonlint) if you come across problems
5. Place the Windows shortcut in the startup directory which should be in `%UserProfile%\Start Menu\Startup`