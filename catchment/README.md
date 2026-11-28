# Station catchment diagram

An animated, looping diagram showing how each way of reaching a station widens
its catchment area and fills the trains. It builds up in four stages:

1. **Walk & drive**: homes within walking distance, plus a small park-and-ride
   lot and a kiss-and-ride curb.
2. **Rail-with-trail**: a trail beside the tracks, with townhomes going up along it.
3. **Feeder trails**: neighbourhood trails through the forest, with apartments
   near the corridor.
4. **Connecting buses**: bus routes to outlying towns. Part of the parking lot
   becomes a parkade with mid-rise homes beside it.

Each stage ends with a train boarding everyone on the platform. Window colours
show how riders arrived (walking, cycling, bus, car). The diagram is
illustrative and shows no figures.

One self-contained file: no external requests, no build step. Visitors who
have reduced motion turned on see a still frame of the finished network.

Live at `https://map.restoreislandrail.com/catchment/`.

## Embed

```html
<iframe id="rir-catchment" src="https://map.restoreislandrail.com/catchment/"
  style="width:100%;height:860px;border:0" title="How connections grow a station's catchment" loading="lazy"></iframe>
<script>
window.addEventListener('message', e => {
  if (e.origin === 'https://map.restoreislandrail.com' && e.data && e.data.type === 'rir-catchment-height')
    document.getElementById('rir-catchment').style.height = e.data.height + 'px';
});
</script>
```

The script is optional: it resizes the frame to fit the diagram at any width.
Without it, the fixed height suits a frame roughly 1000 px wide.
