# Slack PyPi RSS Notifications

While this is not unique to NEMO, it may be useful for maintaining awareness of new versions of NEMO via Slack RSS notifications.

More information about monitoring RSS feeds with Slack can be found on the Slack website at:
[https://slack.com/help/articles/218688467-Add-RSS-feeds-to-Slack](https://slack.com/help/articles/218688467-Add-RSS-feeds-to-Slack)

You can subscribe to a PyPi RSS feed by running the following Slack command in the appropriate Slack channel where you want notifications to appear:

`/feed subscribe https://pypi.org/rss/project/nemo/releases.xml`

It should respond similarly:

```
Slackbot
Feed subscribed: [PyPI recent updates for NEMO](https://pypi.org/rss/project/nemo/releases.xml)
[5.3.1](https://pypi.org/project/nemo/5.3.1/)
NEMO is a laboratory logistics web application. Use it to schedule reservations, control tool access, track maintenance issues, and more.
```
<img width="1125" alt="Screenshot 2024-03-22 at 1 08 25 PM" src="https://github.com/usnistgov/NEMO/assets/1127228/c491b3ea-cfae-4325-8015-bebbb7cc876a">

Furthermore, you can add multiple feeds for each of the various NEMO (or NEMO-CE) packages, by running "`/feed subscribe <url>`" for each:

```
Title: PyPI recent updates for NEMO-publications
URL: https://pypi.org/rss/project/nemo-publications/releases.xml

Title: PyPI recent updates for NEMO-billing
URL: https://pypi.org/rss/project/nemo-billing/releases.xml

Title: PyPI recent updates for NEMO-user-details
URL: https://pypi.org/rss/project/nemo-user-details/releases.xml

Title: PyPI recent updates for NEMO-stockroom
URL: https://pypi.org/rss/project/nemo-stockroom/releases.xml

Title: PyPI recent updates for NEMO-CE
URL: https://pypi.org/rss/project/NEMO-CE/releases.xml

PyPI recent updates for NEMO-reports
URL: https://pypi.org/rss/project/nemo-reports/releases.xml
```