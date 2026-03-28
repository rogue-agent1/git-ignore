# git_ignore

Generate .gitignore files from 13 language/platform templates.

## Usage

```bash
# Generate for Python + Node
python3 git_ignore.py generate python node

# Write to file
python3 git_ignore.py generate python macos ide -o .gitignore

# List templates
python3 git_ignore.py list

# Check for tracked files that should be ignored
python3 git_ignore.py check .
```

## Templates
python, node, go, rust, java, c, macos, linux, windows, ide, docker, terraform, env

## Zero dependencies. Single file. Python 3.8+.
