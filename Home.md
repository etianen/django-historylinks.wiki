Getting started with django-historylinks
========================================

To install django-historylinks, follow these steps:

1.  Install django-historylinks with `pip install django-historylinks`
2.  Add `'historylinks'` to your `INSTALLED_APPS` setting.
3.  Add `'historylinks.middleware.HistoryLinkFallbackMiddleware'` to your `MIDDLEWARE` setting.
4.  Run the command `manage.py migrate`.

**Existing website data:** If you're integrating django-historylinks with an existing site, then you'll also want to run `./manage.py buildhistorylinks` whenever you register an existing model with django-historylinks.


Registering models with django-historylinks
-------------------------------------------

For each model that you want django-historylinks to track, you'll need to add the following code to your project. A good place to
do this is in the `models.py` file, underneath the definition of the model.

```python
from historylinks import shortcuts as historylinks

historylinks.register(YourModel)
historylinks.register(YourOtherModel)
```

**Note:** In django-historylinks 1.1, the import location for registration methods changed. If using django-historylinks < 1.1, use
`import historylinks` instead.

Once you've registered your models with django-historylinks, run the command `manage.py buildhistorylinks` to store the current set of URLs for your models. From now on, any additions, creations or deletions you make to those models will be automatically reflected in the historylinks database.

For more information about registering models with django-historylinks, please visit the [registering models wiki page].

[registering models wiki page]: https://github.com/etianen/django-historylinks/wiki/registering-models


How it works
------------

Whenever you add or change an instance of a model on your site, django-historylinks will store its current URL against a`GenericForeignKey` to that instance. If the URL for that object ever changes (for example, a change to a slug within that object, or a change to your `urls.py`), then django-historylinks will know to redirect any failed attempts to access that URL to that object's new URL.

The `historylinks.middleware.HistoryLinkFallbackMiddleware` intercepts outbound HTTP 404 responses and checks to see whether the requested URL matches a legacy URL that it knows about. If it does, it sends a 301 redirect to the client, ensuring that they are forwarded to the new URL for that object.


More information
----------------

*   [Registering models](https://github.com/etianen/django-historylinks/wiki/registering-models)
*   [Management commands](https://github.com/etianen/django-historylinks/wiki/management-commands)
