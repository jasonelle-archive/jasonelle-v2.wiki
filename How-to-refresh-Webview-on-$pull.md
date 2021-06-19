This is a sample code that demostrates how you can use the `$pull` event to refresh a webview.

### web.html

A simple website that shows the current timestamp. Put this file inside the `file` directory.

```html
<html>
<head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
</head>
<body>
    Refreshed at: <span id="time"></span>
    <script type="text/javascript">
        document.getElementById("time").innerHTML = (new Date()).toString()
    </script>
</body>
</html>
```

### app.json

Note the addition of an empty `sections`. Without it the `$pull` will not trigger properly.

```json
{
    "$jason": {
        "head": {
            "title": "Reload webpage on pull",
            "actions": {
                "$pull": {
                    "type": "$agent.request",
                    "options": {
                        "id": "$webcontainer",
                        "method": "(() => window.location.reload())",
                        "params": []
                    }
                }
            }
        },
        "body": {
            "sections": [{"items": [{}]}],
            "background": {
                "type": "html",
                "url": "file://web.html",
                "action": {
                      "type": "$default"
                },
                "style": {
                    "height": "100%"
                }
            }
        }
    }
}

```