### Browser side
To active logger in the browser you need to set the `debug` key in `localStorage` to a pattern. Open up a console window in the your browser and type:

Will match all:
```
localStorage.debug = '*'
```

Will match decorators from `gme`:
```
localStorage.debug = 'gme:Decorators:**'
```

### Server side
[See discussion in #1626](https://github.com/webgme/webgme/issues/1626)