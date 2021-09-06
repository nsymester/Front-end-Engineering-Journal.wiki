Install EditorConfig on VS Code

Create the following:

file: `.editorconfig`

```EditorConfig
root = true

[*.{js,jsx,less}]
charset = utf-8
indent_style = tab
indent_size = 4
end_of_line = lf
trim_trailing_whitespace = true
insert_final_newline = true
```