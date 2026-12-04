### Build Python + debugpy image
```
docker run . -t debugpy
```

### Setting for Code Runner extension (formulahendry.code-runner)
*.vscode/settings.json*
```json
{
    ....
    "python": "docker run --rm -v $(pwd):$(pwd) pydbg python $fullFileName",
    ...
}
```