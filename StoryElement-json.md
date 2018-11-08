`BaseStoryElement`
```
{
  "type": "words" | "pictures" | "location",
  "time": 1541700420
}
```

`WordsStoryElement extends BaseStoryElement`
```
{
  "type": "words",
  "title": "Deze website",
  "text": "Jarenlang heeft de heer M.G. Meedendorp aan deze website gewerkt, maar er moet nog veel gebeuren"
}
```

`PicturesStoryElement extends BaseStoryElement`
```
{
  "type": "pictures",
  "pictures": [
    {
      "file": "/media/d35271627838594812348217.jpg",
      "caption": "In deze foto is de gekte van de Kaukasische wildernis te zien",
    }
  ]
  "longitude": 1.2345,
  "latitude": 1.2345
}
```

`LocationStoryElement extends BaseStoryElement`
```
{
  "type": "location",
  "name": "Bakoe",
  "longitude": 1.2345,
  "latitude": 1.2345
}

`StoryElement = WordsLocationElement | PicturesLocationElement | LocationStoryElement`