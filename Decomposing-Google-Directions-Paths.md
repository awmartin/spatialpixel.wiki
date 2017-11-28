![](http://spatialpixel.s3.amazonaws.com/examples/slippymapper/google-directions-decomposition.png)

Shows how to access the original points returned by the Google Directions API for a single route. This uses the `.locations` property on the `SlippyLayer` instance typically used to draw Google Directions results.

This requires `spatialpixel` libraries v0.4.0 or later.

```python
import spatialpixel.mapping.slippymapper as slippymapper
import spatialpixel.google.directions as directions


def setup():
    size(1000, 800, P2D)

    global nyc
    nyc = slippymapper.SlippyMapper(40.78, -73.96, 13, 'carto-light', width, height)

    a = (40.808238, -73.959277)
    b = (40.745530, -73.946631)
    global trip
    trip = directions.SlippyLayer('')

    trip.addRoute(a, b, 'bicycling', strokeColor=color(0,255,0))
    nyc.addLayer(trip)

    nyc.render()


def draw():
    background(255)
    nyc.draw()

    noStroke()
    fill(255, 0, 0)
    for loc in trip.routes[0].locations:
        ellipse(nyc.lonToX(loc['lng']), nyc.latToY(loc['lat']), 4, 4)
```