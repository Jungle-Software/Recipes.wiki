### Intro
To make testing easier and faster, we have set up data seeding for the project. This also allows us to run actual e2e tests without needing to mock data.

### How it works
Upon every launch of the Django container, every .json file located in a "fixtures" folder will be loaded into the database. This is also the case for our CI pipeline, which is why this data can also be used for e2e testing.

### Set up your own
You can create your .json fixtures manually, following the existing format:
```
[
  {
    "model": "yourapp.object1",
    "pk": 1,
    "fields": {
      "name": "objectsName"
    }
  },
  {
    "model": "yourapp.object2",
    "pk": 1,
    "fields": {
      "type": "objectsType"
    }
  }
]
```
(only do this if you hate yourself, or if you have minor tweaks to make).

A more efficient method of generating fixtures is to use Django's built in functionality. Once you have created objects for your app through the Django admin or even through your app's UI, you can run `python manage.py dumpdata yourapp` from the Django container root (or using your exec command). This will automatically dump the stored data in .json format. Once this is saved in the correct location, these fixtures will be loaded into the database automatically upon container initialization.