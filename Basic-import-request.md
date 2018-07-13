It is best to start with a basic payload

### Properties
* **meta:** Contains information to be logged when the import has started.
* **settings:** Used to control behaviour during Import.
* **data:** Payload such as Companies, People, Users etc are placed in here.

```javascript
{
  "meta": {
    "created_at": "2018-02-15T17:33:56+0000",
    "feed_name": "The corporation"
  },
  "settings": {
    "version": "0.0.1"
  },
  "data": {
    "people": [],
    "companies": [],
    "users": []
    }
  }
}
```
People, Companies and Users can contain objects that are imported. You can read more about this [here](Model-objects-%7C-First-class)

The Curl request for the API looks like this:

```bash

```
