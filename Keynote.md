<div align=right><kbd><strong>
    <a href="iTunes">← previous</a>
    · · · · · · · · · · · · · ·
    <a href="Messages">next →</a>
</strong></kbd></div>

Adding an image to current slide
--------------------------------

```javascript
let app = Application('Keynote')

app.documents[0].currentSlide.images.push(app.Image({
  file: Path("/path/to/image.jpg")
}))
```

