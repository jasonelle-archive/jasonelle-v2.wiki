This page updates the page: https://jasonelle-archive.github.io/docs/legacy/web/  

...

1. As Component

```text: A self contained HTML text (<html>...</html>), which means everything from script tag to style tag.```

Note:
if using text instead of the url, then that html is executed on the fly, by reading the string. 
Images must be embeded as base64 if you are using that option.
For example:

this will not work
```
  "$jason": {
    "head": {
      "title": "image"
    },
    "body": {
      "style": {
        "background": {
          "type": "html",
          "text": "<html><head><style>html{padding:0;margin:0;margin-top: 64px;}</style><body><img src='some_image.jpg'/></body></html>"
        }
      }
    }
  }
```

But this will work:
```
  "$jason": {
    "head": {
      "title": "image"
    },
    "body": {
      "style": {
        "background": {
          "type": "html",
          "text": "<html><head><style>html{padding:0;margin:0;margin-top: 64px;}</style><body><img src="data:image/png;base64, iVBORw0KGgoAAAANSUhEUgAAADAAAAAwCAYAAABXAvmHAAABt0lEQVRoQ+2Z4U3DMBSEv24AG8AGMAEwATABI0A3YANgAzYANoAJgA1gAmAC0EV2ZEV2XaWpchHJn/5JrPv8nu9d0gUTvxYT188MMHYF5wo4VOC3h4hv4AR46/HsoI+ohfoASIQFxCYAFhCbAowOMQTAqBBDAYwGMSTAoO4SFqvOqRlgG9uerDlXYMsbXF3+/1bgE9ir7o/BDSUXegLODPRVJZQAlsBt9WmDG0oAisrPQd8B8GqgNSfhvQSQnn5V4tIUYJkDeAGOE8FfwI4pwG4O4A64CoJ1kB9MxTdGkwM4Bx6DaP2emgI0OnMA+8BHaBu1j+P1E9u6C5AOMLXRjaN6oG3zLkA6wGSdslDH6zB+EekCxAFm7f3pxnYB4gCz9v40JXQB4gCz9v7wTapp7RQgDjB7708PZQoQT7a995cANBgU4Oy9vwSgAab2sff+HEAcYJPw/hyABti1c+4vDdV4iDXA9A5sm/tLb4gRQANMsdk296fen2shOZB17i8FMlVA1ql/W6xz/yqAe+DCMXICbe6vVeDIFCB9vc1KVAs5B7c296+qgOnmryer+vV3vWXGu2vyAH/8Im+BoI1dnwAAAABJRU5ErkJggg==" /></body></html>"
        }
      }
    }
  }
```


