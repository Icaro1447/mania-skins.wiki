# osu!mania skins API Documentation

Base domain: https://osumaniaskins.com/api/  
please do not abuse this api as this will cause your ip to be banned.

# (GET) /search

## Response example

```JSON
[
  {
    "id": 2,
    "title": "ez2on Frameold Circle",
    "author": "[Evolu]",
    "keys": "4k - 9k",
    "type": "circle",
    "download": "https://drive.google.com/file/d/1gH3K7-D2BQ36Eqe_ou4x0rI67HKlKgls/view",
    "images": [
      "https://media.discordapp.net/attachments/803268208664510474/863638658275999754/imagem_2021-06-26_223749.png.png?width=768&height=432"
    ],
    "tags": [
      "vsrg",
      "tech",
      "kakao-skin"
    ],
    "downloads": 0,
    "views": 0,
    "rating": 0
  },
  {
    "id": 4,
    "title": "arasyzzz",
    "author": "BluePlanet",
    "keys": "4k, 6k & 7k",
    "type": "Bar",
    "download": "https://drive.google.com/file/d/108MNeWpOWIZMdAj9_fmAcFS0pEozrUSH/view",
    "images": [
      "https://media.discordapp.net/attachments/870687839392788491/870792787438739536/arasyzzz_bars.png"
    ],
    "tags": [
      "Pink",
      "Bright",
      "Wide",
      "Edit"
    ],
    "downloads": 0,
    "views": 0,
    "rating": 0
  },
  {
    "id": 5,
    "title": "Shifted 6 Expressive Harmony",
    "author": "The Shifted Project",
    "keys": "1k - 16k",
    "type": "bar",
    "download": "https://shiftpsh.com/ed/6/",
    "images": [
      "https://media.discordapp.net/attachments/803268208664510474/864552709147590676/imagem_2021-06-26_223749.png.png?width=768&height=432"
    ],
    "tags": [
      "flat",
      "pink"
    ],
    "downloads": 0,
    "views": 0,
    "rating": 0
  },
  {
    "id": 6,
    "title": "Sebola's Taiko (v1)",
    "author": "Sebola",
    "keys": "4",
    "type": "Circle",
    "download": "https://drive.google.com/file/d/1jpKAgdIo9sbMPYtGecqH-fwV9iFkwYP9/view?usp=sharing",
    "images": [
      "https://media.discordapp.net/attachments/803268208664510474/812102302042554379/screenshot1004.png?width=760&height=427",
      "https://media.discordapp.net/attachments/803268208664510474/812102300503506965/screenshot1005.png?width=760&height=427",
      "https://media.discordapp.net/attachments/803268208664510474/812102301976100945/screenshot1006.png?width=760&height=427",
      "https://media.discordapp.net/attachments/803268208664510474/812102292416364564/screenshot987.png?width=760&height=427"
    ],
    "tags": [
      "miku",
      "player-skin",
      "sebola",
      "4k",
      "all-modes"
    ],
    "description": "af skin de anime",
    "downloads": 0,
    "views": 0,
    "rating": 0
  }
]
```

### Params
`title` - Search skins by name  
`author` - Search skins by author name  
`keys` - Search skins by keys  
`type` - Search skins by notes type  
`limit` - Define result max length (Default: 50 / Max: 100)  

### Errors
`400` - This means that some parameter is missing or invalid  
`404` - Bruh  
`200` - That means everything worked out  

### Request example
https://osumaniaskins.com/api/search?title=a&limit=5&keys=4