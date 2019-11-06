Every check uses the `site` var, which is in fact an instance of the `Site` object.

*The `Site` object is defined inside [`views.py`](https://github.com/kapt-labs/django-check-seo/blob/a03d6599ee7bb0a1a56ba94545c33a845df2e941/django-check-seo/views.py#L53-L102).*

This object is created directly after the content of the page is downloaded, and contains multiple data:

| Var | Description |
| --- | --- |
| `settings` | Contains all of the settings that are defined in [`django-check-seo/conf/settings.py`](https://github.com/kapt-labs/django-check-seo/blob/a03d6599ee7bb0a1a56ba94545c33a845df2e941/django-check-seo/conf/settings.py#L5-L21).<br />*Tip: you can update the values by creating a `DJANGO_CHECK_SEO_SETTINGS` dict in your `project/settings.py` file, like [we used to do](https://github.com/kapt-labs/django-check-seo/blob/34ba2f056e1835074825c702c5fa9b0f05ee7bae/randomdjangoprojectname/settings.py#L233-L238).* |
| `soup` | `bs4.BeautifulSoup` object, the content of the page you're analyzing (all the html). |
| `content` | `list` of `bs4.element.Tag`. You can iterate over it and look at the content of the website ([source](https://github.com/kapt-labs/django-check-seo/blob/a03d6599ee7bb0a1a56ba94545c33a845df2e941/django-check-seo/views.py#L75)).<br />It contains all of the blocks who have the `container` class (since django cms seems to put all the content in elements with `container` classes). |
| `soup` | `bd4.BeautifulSoup` object, the content of the page you're analyzing (all the html). |
| `soup` | `bd4.BeautifulSoup` object, the content of the page you're analyzing (all the html). |
| `soup` | `bd4.BeautifulSoup` object, the content of the page you're analyzing (all the html). |
| `soup` | `bd4.BeautifulSoup` object, the content of the page you're analyzing (all the html). |