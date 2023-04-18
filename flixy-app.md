Here is everything you must know about flixy `app` class.
flixy `app` is the main class that will serve and run the main `flixy` script.
There is two type of `app` states, we called it `view`. `app` `view` is the place where we will decide how we want our app to be runing.

# normal view - default
This is the default `view` to view a UI on `flixy`.
You don’t have to set any thing to run the UI as this view.
For example:
```python
flixy.app(target=main)
```
Its the same as:
```python
flixy.app(target=main, view=“normal”)
```

### development mode
When you run a flixy `app`, it will by default run as development mode, thats mean `develop = True`..
That will make `flixy` to check for library updates on the background of the script. And it will make it able to raise development warnings and alerts.

To set it, you can use this:
```python
flixy.app(target=main, develop=True)
```




# web_browser view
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

flixy.app(main, view="web_browser", web_port=8000, based_file=__file__)
```

This is so easy bruh!


# Warning and notes
When you start the web_browser view, it will import all the current around file and folders that live on the same main script path.
To use this `dist` folder on your php server, you need to copy the `dist` folder on put it on the first path on root, so you can put it inside a folder, and you should NOT copy the `dist` content and put it as index to the server. It designed to work just with and inside the `dist` folder. So the url may look like this: `https://yourdomain.com/dist/` ..
