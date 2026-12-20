# Daily Learning

## Morning Plannig
-[ ] Check out the [GitHub blog](http://github.blog/) for topic ideas.
-[ ] Learn aboit [GitHub Pages](http://pages.github.com/).
-[ ] Convert my first blog post into an actual webpage.
## Review
Convert an image or video from dark mode to light mode using [ffmpeg](https://www.ffmpeg.org).

```bash
ffmpeg-i input.mp4 -vf "negate,hue=h=180,eq-contrast=1.2:saturation=1.1" output.mp4
```
