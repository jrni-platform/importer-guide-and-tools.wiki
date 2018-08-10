Schedules
----------------

A persons schedule can also be Imported into the system using the Importer. A sample of the JSON below shows how someone can be made available for a single day from 9:00 to 17:00.

```JSON
{
  "name": "Billy Bob",
  "schedules": [
    {
      "when": "2018-07-01",
      "shift": [
        {
          "start_time": "09:00",
          "end_time": "17:00"
        }
      ]
    }
  ]
}
```

You may wish to setup a repeating pattern of availability instead of specific days. For that you can use a method called _shift patterns_.

[here](Model-objects-%7C-First-class)

[https://github.com/BookingBug/importer-guide-and-tools/tree/master/examples](https://github.com/BookingBug/importer-guide-and-tools/tree/master/examples)

If you want to split someones shift into two halves (maybe because of a lunch time) this can also be done.


```JSON
{
  "name": "Billy Bob",
  "schedules": [
    {
      "when": "2018-07-01",
      "shift": [
        {
          "start_time": "09:00",
          "end_time": "12:00"
        },
        {
          "start_time": "13:00",
          "end_time": "17:00"
        }
      ]
    }
  ]
}
```
