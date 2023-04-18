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