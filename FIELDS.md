# Output fields of the Vacasa Reviews Scraper

Generated from the dataset schema of the Actor. `a.b` is a nested field, `a[].b` is a field of every element in a list. Long examples are shortened.
Fields marked **personal** can identify a person, so they have no example here. Leave them out of your export if you don't need them.

| Field | Type | Description | Example |
|---|---|---|---|
| `unitId` | string | Vacasa ID of the rental, the number in its URL | `1004813` |
| `overall` | integer | Overall score, out of 5 | `5` |
| `cleanliness` | integer | How clean the home was, out of 5 | `5` |
| `propertyCondition` | integer | State of the building, furniture and equipment, out of 5 | `4` |
| `service` | integer | Service during the stay, out of 5, `null` if not scored | `5` |
| `recommend` | integer | Recommendation score, out of 10. Don't average it with the other scores | `9` |
| `starRating` | integer | Star rating of the stay, out of 5. Used by the two rating orders | `5` |
| `heading` | string | Title of the review | `Perfect ‘Stay cation’` |
| `review` | string | Full text of the review | `With so many windows facing the beach, the view was…` |
| `response` | string | Reply from the host, `null` if there is none | **personal** |
| `firstName` | string | First name of the guest | **personal** |
| `lastInitial` | string | First letter of the guest's last name | **personal** |
| `reviewId` | string | Vacasa ID of the review | **personal** |
| `date` | string | Date of the review, `YYYY-MM-DD HH:MM:SS+00:00`. The time is always midnight UTC | `2026-11-05 00:00:00+00:00` |
