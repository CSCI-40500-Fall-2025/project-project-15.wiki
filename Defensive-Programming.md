Input Validation
https://github.com/CSCI-40500-Fall-2025/project-project-15/blob/ec8ea4a6df190ff88e77d4c9af2cad2fd698a53d/validation.py

There isn't really any "real" user input like you would expect in any other app, since this is meant to be an internal tool, but the input validation would apply to the commit messages that the dev writes.

* Tests for valid commit messages, ensuring that there is a type of commit listed that follows the format (this allows the readme to be updated more intelligently)

* Also tests for valid directory paths, since this is important for locating the README file and where to write to (this will be super important as we develop our project)