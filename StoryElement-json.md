`BaseStoryElement`
```
{
  "type": "words" | "pictures" | "location",
  "expeditieId": "d35271627838594812348217", // Not transferred over socket
  "personId": "d35271627838594812348217",
  "time": 1541700420,
  "longitude"?: 1.2345,
  "latitude"?: 1.2345
}
```
-> Locatie op kaart waarschijnlijk aan de hand van tijd bepalen (zodat het bij de track past).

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
      "caption": "In deze foto is de gekte van de Kaukasische wildernis te zien"
    }
  ]
}
```

`LocationStoryElement extends BaseStoryElement`
```
{
  "type": "location",
  "name": "Bakoe"
}

`StoryElement = WordsLocationElement | PicturesLocationElement | LocationStoryElement`