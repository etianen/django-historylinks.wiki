Management commands
===================

django-historylinks comes with a number of additional django-admin.py management commands, detailed below.

buildhistorylinks
-----------------

Saves a history link for every registered model in your database. This command should be run whenever you register a new model with django-historylinks.

```
django-admin.py buildhistorylinks
```