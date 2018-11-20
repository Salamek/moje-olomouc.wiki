# Just storage of bugs


## Global
- [ ] **INCONSISTENCY** GET API uses and accepts only YYYY-MM-DDTHH:mm:ss, That is ISO8601, but data returned by GET API uses YYYY-MM-DD HH:mm:ss
- [ ] **DOC** GPS validation regexp is invalid `/^\d{2}\.\d{3+}$/`
- [ ] **BUG** GPS returned from api/export/events ID: 347 is not matching correct regex `/^-?\d{2}\.\d{3,}$/`
- [ ] **DOC** Len limits are missing at string parameters
## Export

### Articles
- [ ] **NIY?** `https://www.olomouc.app/api/export/articles` is not working

### Article Categories
- [ ] **X** I dont have valid apiKey for exports/article-categories

### Place Categories
- [ ] **X** I dont have valid apiKey for exports/place-categories

### Places
- [ ] **X** I dont have valid apiKey for exports/places

### Important messages
- [ ] **NIY?** /api/export/important-messages is not implemented on API side

## Import

### Events
- [ ] **BUG** /api/import/event crashes when fee = null
- [ ] **BUG** /api/import/event crashes when facebookUrl = null
- [ ] **BUG** /api/import/events wont accept my GPS cords:
Request:
```
[event] => Array
        (
            [title] => TEsting event
            [description] => This is a test
            [startAt] => 2018-12-07 21:00:00
            [endAt] => 2018-12-08 04:00:00
            [placeDesc] => Nekde
            [placeLat] => 49.5805120
            [placeLon] => 17.2428468
            [categoryIdsArr] => Array
                (
                    [0] => 6
                )

            [images] => Array
                (
                )

        )

```

Response:
```
[code] => 0
    [message] => Import zpracován
    [statusCode] => 200
    [data] => Array
        (
            [0] => stdClass Object
                (
                    [data] => stdClass Object
                        (
                            [errors] => Array
                                (
                                    [0] => stdClass Object
                                        (
                                            [code] => -17
                                            [message] => Nesprávná zeměpisná šířka
                                        )

                                )

                        )

                    [code] => -1
                    [message] => Validace událostí neúspěšná
                )

        )

    [isError] => 
)

```