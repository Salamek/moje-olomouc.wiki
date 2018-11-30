# Just storage of bugs


## Global
- [ ] **INCONSISTENCY** api/export/events accepts YYYY-MM-DDTHH:mm:ss, that is ISO8601, but data returned by it uses YYYY-MM-DD HH:mm:ss
- [ ] **INCONSISTENCY** api/import/events accepts YYYY-MM-DD HH:mm:ss, not YYYY-MM-DDTHH:mm:ss what a mess...
- [ ] **INCONSISTENCY** api/export/events use string for GPS lon/lat variables, but import API uses float!
- [ ] **BUG** GPS returned (49.59) from api/export/events ID: 347 is not matching correct regex `/^-?\d{2}\.\d{4,}$/`
- [ ] **BUG** GPS returned (49.594) from api/export/places ID: 19 is not matching correct regex `/^-?\d{2}\.\d{4,}$/`
- [ ] **DOC** Len limits are missing at string parameters
- [ ] **UX** New Unauthorized events/places/etc. should be deleted ASAP without any Authorization
- [ ] **LOL** Looks like API is NOT using trasactions!!! :smile: I was able to create half broken events (API response was ERROR)
## Export

### Important messages
- [ ] **NIY?** /api/export/important-messages is not implemented on API side

## Import

### Events
- [ ] **BUG** /api/import/event crashes when fee = null
- [ ] **BUG** /api/import/event crashes when facebookUrl = null
- [ ] **BUG** /api/import/event crashes on multiple images added, but event is still created :smile: only single image is working
