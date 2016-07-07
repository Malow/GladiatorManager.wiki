* **GetMercenaries - POST /getmercenaries**
 + Request-parameters
   + string email
    + string authToken    
```json 
{
  "email": "test@test.com",
  "authToken": "BBHUOUQWIUE9690QGIUWE"
}
```
 + Response-parameters
   + bool result
    + Mercenary[] mercenaries  
```json
{
  "mercenaries": [
    {
      "id": 1,
      "name": "test test",
      "level": 2,
      "xp": 19,
      "age": 25,
      "strength": 16,
      "agility": 16,
      "constitution": 14,
      "intelligence": 6,
      "willpower": 11
    },
    {
      "id": 2,
      "name": "test2 test2",
      "level": 3,
      "xp": 32,
      "age": 31,
      "strength": 10,
      "agility": 9,
      "constitution": 12,
      "intelligence": 17,
      "willpower": 10
    }
  ],
  "result": true
}
```

-