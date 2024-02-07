Usage example:

```JavaScript
GPX2GeoJSON.fromURL("fells_loop.gpx").then((geojson) => {
  console.log(geojson);
});
```

## Calling

| Method | Description |
|--|--|
| `GPX2GeoJSON.fromURL(url, options)` | Reads the GPX file from the given `url` and returns a [Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise) that will resolve in the GeoJSON object. |
| `GPX2GeoJSON.fromDocument(document, options)` | Expects a [Document](https://developer.mozilla.org/en-US/docs/Web/API/Document) object, created by parsing a GPX file, and returns the GeoJSON object. |
| `GPX2GeoJSON.fromText(text, options)` | Parses the given `text` (string) as GPX file and returns the GeoJSON object |

All three methods optionally accept a `options` object.

## Options

| Option | Type | Default | Description |
|--|--|--|--|
| addAltitude | Boolean | false | If set to true, then a third coordinate is added wherever the GPX file has an &lt;ele&gt; tag for a point. Disabled by default as it increases runtime and is mostly not needed for map display. |
