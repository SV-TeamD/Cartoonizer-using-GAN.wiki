`.pylintrc`
```
disable=C0111, # missing module docstring (missing-docstring)
        C0114, # missing module docstring (missing-module-docstring)
        E0401 # Unable to import

# for import custom modules
init-hook=import sys;sys.path.append('./modelserver');sys.path.append('./webserver')
```

`.vscode`
```
{
  "python.linting.pylintEnabled": true,
  "python.linting.enabled": true,
  "python.linting.pylintPath": "[python_env]/pylint",
  "python.formatting.autopep8Path": "[python_env]/autopep8",
  "python.analysis.extraPaths": [
    "./modelserver",
    "./webserver"
  ]
}
```