`StoryElement`
```
{
  "type": "words" | "pictures" | "location",
  "time": 1541700420
}
```

`WordsStoryElement extends StoryElement`
```
{
  "type": "words",
  "title": "Deze website",
  "text": "Jarenlang heeft de heer M.G. Meedendorp aan deze website gewerkt, maar er moet nog veel gebeuren"
}
```

`PicturesStoryElement extends StoryElement`
```
{
  "type": "pictures",
  "file": MediaFileEmbedded,
  "caption": "In deze foto is de gekte van de Kaukasische wildernis te zien",
  "longitude": 1.2345,
  "latitude": 1.2345
}
```

`LocationStoryElement extends StoryElement`
```
{
  "type": "location",
  "name": "Bakoe",
  "longitude": 1.2345,
  "latitude": 1.2345
}