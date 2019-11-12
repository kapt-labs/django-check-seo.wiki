We are using [djangocms-page-meta](https://github.com/nephila/djangocms-page-meta) to allow our users to populate the meta tags on their pages.

This application for django cms adds the old [`keywords`](https://djangocms-page-meta.readthedocs.io//en/latest/usage.html#generic-html) meta tag to the pages, and django-check-seo uses this tag to fill in the list of keywords used by many of its checks.

You need to have a `keywords` meta tag on your page, or else here the problems & warnings that will be displayed:

### Problems

| Name | Source |
| --- | --- |
| **`No meta keywords`**<br />*(populates keywords list used by all the other checks)* | [check_keywords.py](https://github.com/kapt-labs/django-check-seo/blob/49e526369676c5295b4fceb642bd9e5d432902f2/django-check-seo/checks/check_keywords.py#L33) |
| `No keyword in h1` | [check_h1.py](https://github.com/kapt-labs/django-check-seo/blob/49e526369676c5295b4fceb642bd9e5d432902f2/django-check-seo/checks/check_h1.py#L61) |
| `No keyword in URL` | [check_keyword_url.py](https://github.com/kapt-labs/django-check-seo/blob/49e526369676c5295b4fceb642bd9e5d432902f2/django-check-seo/checks/check_keyword_url.py#L22) |
| `Title do not contain any keyword` | [check_title.py](https://github.com/kapt-labs/django-check-seo/blob/49e526369676c5295b4fceb642bd9e5d432902f2/django-check-seo/checks/check_title.py#L64) |
| `No keyword in first sentence` | [keyword_present_first_paragraph.py](https://github.com/kapt-labs/django-check-seo/blob/49e526369676c5295b4fceb642bd9e5d432902f2/django-check-seo/checks/keyword_present_first_paragraph.py#L27) |

### Warnings

| Name | Source |
| --- | --- |
| `No keyword in meta description` | [check_description.py](https://github.com/kapt-labs/django-check-seo/blob/49e526369676c5295b4fceb642bd9e5d432902f2/django-check-seo/checks/check_description.py#L82) |
| `No keyword in h2` | [check_h2.py](https://github.com/kapt-labs/django-check-seo/blob/49e526369676c5295b4fceb642bd9e5d432902f2/django-check-seo/checks/check_h2.py#L48) |