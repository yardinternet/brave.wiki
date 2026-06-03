1. Update WordPress naar `6.1.* `

`composer require johnpbloch/wordpress "6.1.*" johnpbloch/wordpress-core "6.1.*"`

2. Check of het project een `blocks.js` heeft. Zo ja, verwijder deze twee blocks uit de `unusedCoreBlocks`:
```
core/comments-query-loop
core/post-comments
```

3. En voeg deze toe aan de `unusedCoreBlocks`:

```
'core/comments',
```

4. Check of het project een `theme.json` heeft. Zo ja, voeg het volgende `styles` object toe na het `settings` object

```
{
  "$schema": "https://schemas.wp.org/trunk/theme.json",
  "version": 2,
  "settings": {
    ...
  },
  "styles": {
    "elements": {
      "button": {
        "typography": {
          "fontSize": "",
          "fontFamily": "",
          "lineHeight": "",
          "textDecoration": ""
        },
        "color": {
          "text": "",
          "background": ""
        },
        "border": {
          "width": ""
        },
        "spacing": {
          "padding": {}
        }
      }
    }
  }
}

```

> Gutenberg heeft default button CSS geïntroduceerd in de editor. Deze CSS is specifieker en overschrijft onze `/button/shared.scss`. Door lege waardes mee te geven aan de `theme.json`, wordt deze default CSS niet gegenereerd. 



