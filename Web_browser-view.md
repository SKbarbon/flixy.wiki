This type of `app` `view` is interesting.
This view will make your app run fully on the browser!!

### How does it work ?
This is work by creating a `dist` folder that will contain all the necessary files and folders!
Then it will open a webview that show up the dist content. You can take this folder into a php server!

But really more deeper, how does it work ?
It uses `pyodide` to run python on client-side, and it use a flutter-python-wraped for python by a cool python library called `flet`.

### usage
The usage is very simple and similar to normal view.
You just need to set the view to `web_browser`!!
This is an example:
```python
from flixy import *
import flixy

def main (page:flixy.Page):
	page.add(flixy.Text("Hi"))
	page.update()

flixy.app(main, view="web_browser", web_port=8000)
```

This is so easy bruh!


# Warning and notes
To use this `dist` folder on your php server, you need to copy the `dist` folder on put it on the first path on root, so you can put it inside a folder, and you should NOT copy the `dist` content and put it as index to the server. It designed to work just with and inside the `dist` folder. So the url may look like this: `https://yourdomain.com/dist/` ..

