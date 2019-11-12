What do you need to do in order to add the `django-check-seo` shortcut inside your DjangoCMS bar ?

![image](https://user-images.githubusercontent.com/45763865/68676745-f1ca8b80-055a-11ea-9d14-454c3ef36011.png)

Add the content of this file directly inside your `django_project_name/` folder (same level as `static/`, `templates/`, `settings.py`, `urls.py`...) :

![image](https://user-images.githubusercontent.com/45763865/68677248-0d826180-055c-11ea-9e7a-e5da68d1818c.png)


----

## `cms_toolbars.py`
```python
# Third party
from cms.toolbar_base import CMSToolbar
from cms.toolbar_pool import toolbar_pool


class DjangoSeoToolbar(CMSToolbar):
    def populate(self):

        self.toolbar.add_sideframe_item(
            "Check SEO",  # text
            "/django-check-seo?page="
            + str(self.request.path),  # url (+ current page passed as a GET parameter)
        )


# register the toolbar
toolbar_pool.register(DjangoSeoToolbar)
```