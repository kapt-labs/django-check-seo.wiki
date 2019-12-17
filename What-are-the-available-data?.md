Every check uses the `site` var, which is in fact an instance of the `Site` object.

*The `Site` object is defined inside [`checks/site.py`](https://github.com/kapt-labs/django-check-seo/blob/master/django-check-seo/checks/site.py).*

This object is created right after downloading the content of the page and contains several data:

| Var | Description |
| --- | --- |
| `settings` | Contains all of the settings that are defined in [`django-check-seo/conf/settings.py`](https://github.com/kapt-labs/django-check-seo/blob/a03d6599ee7bb0a1a56ba94545c33a845df2e941/django-check-seo/conf/settings.py#L5-L21).<br />*Tip: you can update the values by creating a `DJANGO_CHECK_SEO_SETTINGS` dict in your `project/settings.py` file, like [we used to do](https://github.com/kapt-labs/django-check-seo/blob/34ba2f056e1835074825c702c5fa9b0f05ee7bae/randomdjangoprojectname/settings.py#L233-L238).* |
| `soup` | `bs4.BeautifulSoup` object, the content of the page you're analyzing (all the html, without nav & footer). |
| `content` | `list` of `bs4.element.Tag`. You can iterate over it and look at the content of the website ([source](https://github.com/kapt-labs/django-check-seo/blob/a03d6599ee7bb0a1a56ba94545c33a845df2e941/django-check-seo/views.py#L75)).<br />It contains all of the blocks who have the `container` class (since django cms seems to put all the content in elements with `container` classes). |
| `content_text` | `str` that contain all the textual content of the `content` var. Used in the html page to present the parsed content: [img](https://user-images.githubusercontent.com/45763865/68316406-b4c54b80-00b9-11ea-98ac-7440f764eed7.png). |
| `full_url` | The full url (used to know if keywords are present in the url). |
| `keywords` | A list populated by `check_keywords.py`, that contains the keywords of the page (found in the meta keywords tag). |
| `problems` | list of `custom_list` that will be displayed: <br />`  "name": "name of error",`<br />`  "settings": "settings",`<br />` "found": "custom string"`,<br />` "searched_in": "custom list"`,<br />`  "description": "description of the problem"` |
| `warnings` | list of `custom_list` that will be displayed: <br />`  "name": "name of warning",`<br />`  "settings": "settings",`<br />` "found": "custom string"`,<br />` "searched_in": "custom list"`,<br />`  "description": "description of the warning"` |
| `success` | list of `custom_list` that will be displayed: <br />`  "name": "name of success",`<br />`  "settings": "settings",`<br />` "found": "custom string"`,<br />` "searched_in": "custom list"`,<br />`  "description": "description of the success"` |