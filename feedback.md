# How to get feedback?

Every time an Import is started its given a new ID. This ID can be used to retrieve information about an on-going or finished import.

The ID (also called _internal_reference_) is in the format of a GUID `xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx`.

Using this ID you can retrieve a summary about an Import. The url below is an example of how to do this.

GET `/api/v1/admin/{{company_id}}/imports/{{ID}}`

```JSON
{
    "internal_reference": "ae83c742-406b-4be6-b3c8-141a8122a920",
    "feed_name": "The corporation",
    "created_at": "2018-08-09T10:53:41Z",
    "started_at": "2018-08-09T10:53:41Z",
    "completed_at": "2018-08-09T10:53:57Z",
    "status": "completed",
    "objects_to_import": 34,
    "objects_imported": 32
}

You can also get feedback on each object that as imported. This includes a _status_ of what happened to the object. The _object_type_ to state what the object was. And the _object_external_id_ to link to back to the external_id of the object.

```JSON
{
    "internal_reference": "ae83c742-406b-4be6-b3c8-141a8122a920",
    "objects": [
        {
            "status": "updated",
            "object_type": "user",
            "object_external_id": "116dept"
        },
        {
            "status": "updated",
            "object_type": "user",
            "object_external_id": "aa7852"
        }
    ]
}
```

### Possible Statues and what they mean?
* *updated* - Bookingbug was updated with data from the feed.
* *skipped* - No update needed. Most likely the last_modified was greater in BookingBug
* *failed* - Object was not updated because a piece of data was invalid
* *error* - Something went wrong inside BookingBug while trying to preform the update
