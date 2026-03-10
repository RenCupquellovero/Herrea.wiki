Users are stored as JSON files in:

```
data/users/
```

Example:

```json
{
  "username": "alex",
  "password": "hunter2",
  "team": "alpha",
  "privilege": "readwrite"
}
```

## Privileges
- `readwrite` — admin  
- `readonly` — public  

## Teams
Teams isolate inventory data.