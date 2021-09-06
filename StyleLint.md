Install StyleLint on VS Code

Create the following:

file: `.stylelintrc.json`

```json
{
	"ignoreFiles": ["**/*.js"],
	"rules": {
		"block-closing-brace-newline-after": "always",
		"block-no-empty": true,
		"block-opening-brace-newline-after": "always",
		"color-hex-length": "long",
		"color-named": "never",
		"comment-whitespace-inside": "always",
		"declaration-no-important": true,
		"declaration-block-no-duplicate-properties": true,
		"declaration-block-no-redundant-longhand-properties": true,
		"declaration-block-no-shorthand-property-overrides": true,
		"declaration-block-semicolon-newline-after": "always",
		"declaration-block-single-line-max-declarations": 1,
		"declaration-block-trailing-semicolon": "always",
		"declaration-bang-space-after": "never",
		"declaration-colon-space-after": "always",
		"declaration-colon-space-before": "never",
		"declaration-empty-line-before": "never",
		"length-zero-no-unit": true,
		"function-comma-space-after": "always",
		"max-nesting-depth": 3,
		"media-feature-name-no-vendor-prefix": true,
		"no-descending-specificity": true,
		"no-duplicate-selectors": true,
		"property-no-vendor-prefix": true,
		"selector-list-comma-newline-after": "always",
		"selector-max-empty-lines": 0,
		"selector-no-vendor-prefix": true,
		"shorthand-property-no-redundant-values": true,
		"string-quotes": "double",
		"value-list-comma-space-after": "always",
		"value-no-vendor-prefix": true,
		"indentation": "tab"
	  }
}
```