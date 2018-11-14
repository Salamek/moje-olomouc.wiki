# Just storage of bugs


## Global

- [ ] GPS validation regexp is invalid `/^\d{2}\.\d{3+}$/`
- [ ] GPS returned from api/export/events ID: 347 is not matching correct regex `/^-?\d{2}\.\d{3,}$/`
- [ ] Len limits are missing at string parameters
- [ ] API Do not support nullables for primitives!, Well we must just ignore that variable from payload when is null... personally i rather use null...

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