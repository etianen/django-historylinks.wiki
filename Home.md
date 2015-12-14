Getting started with django-historylinks
========================================

To install django-historylinks, follow these steps:

1.  Checkout the latest django-historylinks release and copy or symlink the `src/historylinks` directory into your `PYTHONPATH`.
2.  Add `'historylinks'` to your `INSTALLED_APPS` setting.
3.  Add `'historylinks.middleware.HistoryLinkFallbackMiddleware'` to your `MIDDLEWARE_CLASSES` setting.
4.  Run the command `manage.py syncdb`.

If you're using [south][] in your project, then you'll need to run `manage.py migrate` instead of `manage.py syncdb`.

[south]: http://south.aeracode.org/ "South - intelligent schema and data migrations for Django projects"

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

Once you've registered your models with django-historylinks, run the command `manage.py buildhistorylinks` to store the current set of URLs for your models. From now on, any additions, creations or deletions you make to those models will automatically reflected in the historylinks database.

For more information about registering models with django-historylinks, please visit the [registering models wiki page].

[registering models wiki page]: https://github.com/etianen/django-historylinks/wiki/registering-models


How it works
------------

Whenever you add or change a model in your site, django-historylinks will store it's current URL against a`GenericForeignKey` to that model. If the URL for that model ever changes (for example, a change to a slug within that model, or a change to your `urls.py`), then django-historylinks will know to redirect any failed attempts to access that URL to the new URL of that model.

The `historylinks.middleware.HistoryLinkFallbackMiddleware` intercepts outbound HTTP 404 responses and checks to see whether the requested URL matches a legacy model URL that it knows about. If it does, then it sends a 301 redirect to the client, ensuring that they are forwarded on to the new URL for that model.


More information
----------------

*   [Registering models](https://github.com/etianen/django-historylinks/wiki/registering-models)
*   [Management commands](https://github.com/etianen/django-historylinks/wiki/management-commands)
