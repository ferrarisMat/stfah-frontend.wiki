### Actions
```
[
  {
    "id": "steps",
    "name": "Amount of steps",
    "scorePerUnit": 0.5
  },
  {
    "id": "netflix",
    "name": "Watching Netflix",
    "scorePerUnit": 50
  },
  {
    "id": "supermarket",
    "name": "Go shopping",
    "scorePerUnit": -300
  },
  {
    "id": "dog",
    "name": "walking the do",
    "scorePerUnit": -150
  },
  {
    "id": "sleep",
    "name": "Hours of sleep",
    "scorePerUnit": 30
  },
  {
    "id": "terrace",
    "name": "Spending time on the terrace",
    "scorePerUnit": 20
  },
  {
    "id": "garden",
    "name": "Gardening",
    "scorePerUnit": 30
  },
  {
    "id": "medical",
    "name": "Medical appointment",
    "scorePerUnit": -200
  },
  {
    "id": "bike",
    "name": "Bike ride",
    "scorePerUnit": -10
  },
  {
    "id": "jogging",
    "name": "Jogging",
    "scorePerUnit": -20
  },
  {
    "id": "videogames",
    "name": "Playing video games",
    "scorePerUnit": 1
  }
]
```

### Profile
```
[
  {
    "id": "name",
    "type": "string",
    "default": ""
  },
  {
    "id": "children",
    "type": "number",
    "default": 0
  },
  {
    "id": "housemates",
    "type": "number",
    "default": 0
  },
  {
    "id": "accomodation",
    "type": "select",
    "default": "house",
    "options": ["apartment", "house", "cabin", "tent"]
  },
  {
    "id": "location",
    "type": "select",
    "default": "city",
    "options": ["city", "countryside", "coast", "mountains"]
  },
  {
    "id": "garden",
    "type": "boolean",
    "default": false
  },
  {
    "id": "terrace",
    "type": "boolean",
    "default": false
  },
  {
    "id": "netflix",
    "type": "boolean",
    "default": false
  }
]
```

### User profile
```
{
  "name": "Molly Weasley",
  "children": 7,
  "housemates": 8,
  "accommodation": "house",
  "location": "countryside",
  "garden": true,
  "terrace": true,
  "netflix": true
}
```

### User data
```
[
  {
    "date": "2020-04-04T09:15:30.813Z",
    "action": "netflix",
    "value": 3
  },
  {
    "date": "2020-04-04T09:15:30.813Z",
    "action": "supermarket",
    "value": true
  },
  {
    "date": "2020-04-04T09:15:30.813Z",
    "action": "jogging",
    "value": 56
  },
  {
    "date": "2020-04-03T09:15:30.813Z",
    "action": "netflix",
    "value": 5
  },
  {
    "date": "2020-04-03T09:15:30.813Z",
    "action": "videogames",
    "value": 3
  },
  {
    "date": "2020-04-02T09:15:30.813Z",
    "action": "netflix",
    "value": 4
  }
]
```