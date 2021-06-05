This is a sample code that demostrates how you can use the `$pull` event to refresh a webview.

### web.html

A simple website that shows the current timestamp. Put this file inside the `file` directory.

```html
<html>
<body>
    Refreshed at: <span id="time"></span>
    <script type="text/javascript">
        document.getElementById("time").innerHTML = (new Date()).toString()
    </script>
</body>
</html>
```

### app.json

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
            "background": {
                "type": "html",
                "url": "file://web.html",
                "action": {
                    "trigger": "$default"
                },
                "style": {
                    "progress": "rgba(0,0,0,0)"
                }
            }
        }
    }
}
```