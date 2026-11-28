# Station catchment diagram

An animated, looping diagram showing how each way of reaching a station widens
its catchment area and fills the trains. The guided tour builds up in four stages:

1. **Walk & drive**: homes within walking distance, a small park-and-ride lot
   and a kiss-and-ride curb.
2. **Rail-with-trail**: a trail beside the tracks, with townhomes going up along it.
   A freight train passes through.
3. **Feeder trails**: neighbourhood trails through the forest, with trail bridges
   over the creek and apartments near the corridor.
4. **Connecting buses**: buses wait for each train. Part of the parking lot
   becomes a parkade with mid-rise homes beside it.

The tour ends on a closing card with the Restore Island Rail logo, a link to the
petition (https://www.change.org/RestoreIslandRail) and restoreislandrail.com.

Other features:

- **Build your own:** visitors switch the rail-with-trail, feeder trails, buses,
  transit-oriented homes and driving on and off, and watch the catchment and
  the trains change.
- **Hover or tap** on any feature for a one-line explanation.
- **English and French:** the EN | FR switch sits beside the controls;
  `?lang=fr` in a link opens it in French. The French is machine-assisted and
  would benefit from review by a French speaker.
- Homes inside the catchment pulse and turn teal as it reaches them. Train
  windows, and the "Riders per train" row at the top, show how each rider
  arrived (walking, cycling, bus, car).
- Visitors who have reduced motion turned on see a still frame of the finished
  network. The animation pauses when scrolled out of view.

One self-contained file: no external requests, no build step. The diagram is
illustrative and shows no figures.

Live at `https://map.restoreislandrail.com/catchment/`.

## Embed

```html
<iframe id="rir-catchment" src="https://map.restoreislandrail.com/catchment/"
  style="width:100%;height:900px;border:0" title="How connections grow a station's catchment" loading="lazy"></iframe>
<script>
window.addEventListener('message', e => {
  if (e.origin === 'https://map.restoreislandrail.com' && e.data && e.data.type === 'rir-catchment-height')
    document.getElementById('rir-catchment').style.height = e.data.height + 'px';
});
</script>
```

The script is optional: it resizes the frame to fit the diagram at any width.
Without it, the fixed height suits a frame roughly 1000 px wide. Add
`?lang=fr` to the `src` for a French page.

## Recording a video

`?video` opens a 1920×1080 layout with the animation paused. In the browser
console, `RIR.restart()` resets it and `RIR.step(1/30)` advances one frame,
so a headless browser can capture one frame at a time.
`RIR.loopLength()` gives the length of one loop in seconds.
