## Django VS-Code Settings

The following settings include

- Django template highlighting
- Automatically completes HTML tags (\<div\> → \</div\>)
- Automatically rename paired HTML tags on edit
- Auto format on save via `jsbeautify`
- Tab size: 2

Note that the `django-html` filetype is highlighted via the Django plugin, but doesn't work with VS Code's html formatter. Hence, we're using jsbeautify.

### Plugins
- Django: `batisteo.vscode-django`
- Auto Close Tag: `formulahendry.auto-close-tag`
- Auto Rename Tag: `formulahendry.auto-rename-tag`
- Beautify: `hookyqr.beautify`

### .jsbeautifyrc
```json
{
  "indent-size": 2
}
```

### settings.json
```json
{
  "editor.formatOnSave": true,
  "[django-html]": {
    "editor.tabSize": 2,
  },
  "[html]": {
    "editor.tabSize": 2,
    "editor.insertSpaces": true
  },
  "beautify.language": {
    "html": [
      "htm",
      "html",
      "django-html"
    ]
  },
  "auto-close-tag.activationOnLanguage": [
    "xml",
    "ejs",
    "jinja",
    "erb",
    "django-html"
  ],
  "auto-rename-tag.activationOnLanguage": [
    "xml",
    "ejs",
    "jinja",
    "erb",
    "django-html"
  ],
}
```