### Actions
```
[
  {
    "id": "steps",
    "name": "Amount of steps",
    "scorePerUnit": 0.5,
    "type": "number"
  },
  {
    "id": "netflix",
    "name": "Watching Netflix",
    "scorePerUnit": 50,
    "type": "number"
  },
  {
    "id": "supermarket",
    "name": "Go shopping",
    "scorePerUnit": -300,
    "type": "boolean"
  },
  {
    "id": "dog",
    "name": "walking the dog",
    "scorePerUnit": -150,
    "type": "boolean"
  },
  {
    "id": "sleep",
    "name": "Hours of sleep",
    "scorePerUnit": 30,
    "type": "number"
  },
  {
    "id": "terrace",
    "name": "Spending time on the terrace",
    "scorePerUnit": 20,
    "type": "number"
  },
  {
    "id": "garden",
    "name": "Gardening",
    "scorePerUnit": 30,
    "type": "number"
  },
  {
    "id": "medical",
    "name": "Medical appointment",
    "scorePerUnit": -200,
    "type": "boolean"
  },
  {
    "id": "bike",
    "name": "Bike ride",
    "scorePerUnit": -10,
    "type": "number"
  },
  {
    "id": "jogging",
    "name": "Jogging",
    "scorePerUnit": -20,
    "type": "number"
  },
  {
    "id": "videogames",
    "name": "Playing video games",
    "scorePerUnit": 1,
    "type": "number"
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