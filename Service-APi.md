

## /api/articles

### GET /api/articles

```
GET /api/article?
  where[feedname]=ABC+LOCAL&
  
```

#### Params

- filter
  - []
-


#### Response

```
{
  id: 12321
  feedname: "WTTW",
  url: "http://something.com"
}
```


### GET /api/articles/count

```
GET /api/article/count?
  where[feedname]=ABC+LOCAL&
  groupBy[][created]=day&groupBy[]=category
```

```
where: {
  feedname: "ABC LOCAL",
  groupBy: [{created: "day"}, "category"]
}
```

#### Params

- filter
  - []
-


#### Response

```
{
  created: "Nov 12",
  count: 57,
  category: "homicide"
}
```