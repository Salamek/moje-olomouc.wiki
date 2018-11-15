# Just storage of bugs


## Global
- [ ] Documentation says "Čas začátku události. Ve formátu ISO-8601" but "2018-12-07T21:00:00" or 2018-12-08T04:00:00+0000 is not supported see: https://www.w3.org/TR/NOTE-datetime
- [ ] It looks like this API supports multiple entities in one request ? Needs to be tested (BC)
- [ ] GPS validation regexp is invalid `/^\d{2}\.\d{3+}$/`
- [ ] GPS returned from api/export/events ID: 347 is not matching correct regex `/^-?\d{2}\.\d{3,}$/`
- [ ] Len limits are missing at string parameters
- [x] API Do not support nullables for primitives!, Well we must just ignore that variable from payload when is null... personally i rather use null...

## Export

### Articles
- [ ] `https://www.olomouc.app/api/export/articles` is not working

### Article Categories
- [ ] I dont have valid apiKey for exports/article-categories

### Place Categories
- [ ] I dont have valid apiKey for exports/place-categories

### Places
- [ ] I dont have valid apiKey for exports/places

### Important messages
- [ ] /api/export/important-messages is not implemented on API side

## Import

### Events
- [ ] /api/import/event crashes when fee = null
- [ ] /api/import/event crashes when facebookUrl = null
- [ ] When call is not crashing ^ with incorrect data it returns isError = false (BC):

```
(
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
                                            [code] => -25
                                            [message] => Nesprávný čas začátku
                                        )

                                    [1] => stdClass Object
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
- [ ] api/import/events wont accept my GPS cords:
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