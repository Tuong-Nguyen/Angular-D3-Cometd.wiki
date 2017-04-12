# Type of easing
* linear
* quadIn
* quadOut
* quadInOut
* cubicIn
* cubicOut
* cubicInOut
* polyIn
* polyOut
* polyInOut
* sinIn
* sinOut
* sinInOut
* expIn
* expOut
* expInOut
* circleIn
* circleOut
* circleInOut
* bounceIn
* bounceOut
* bounceInOut
* backIn
* backOut
* backInOut
* elasticIn
* elasticOut
* elasticInOut

If an easing function is not specified, the default used is cubic and if `In`, `Out` or `InOut` aren't specified, the default is `InOut` except for __bounce__ and __elastic__ which use `Out`. Therefore we can use `.ease(d3.easePoly)` which is an alias for `.ease(d3.easePolyInOut)`. `easePoly` is also an alias for `easeCubic` (and vice versa).

# References
* [Easing explorer](https://bl.ocks.org/mbostock/248bac3b8e354a9103c4) - This is very helpful for understanding the behavior of each type of ease.
* [Easing checker](http://bl.ocks.org/hunzy/9929724)
* [Transition easing](https://leanpub.com/d3-t-and-t-v4/read#leanpub-auto-transition-easing)
* [D3 Ease API references](https://github.com/d3/d3-ease)
* [Transition easing comparison in V4](https://bl.ocks.org/d3noob/1ea51d03775b9650e8dfd03474e202fe)
* [Easing equations](http://gizma.com/easing/)