To get all needed information, we use the restful service from GooglePlay.

You can find our implementation in these files:
* [ScraPlay.py](https://github.com/privacyrating/general/blob/master/scrape/ScraPlay.py)
(Our library to extract the information from GooglePlay)
* [Scrape.py](https://github.com/privacyrating/general/blob/master/scrape/Scrape.py)
(new implementation based on the version by M. Hatamian)

To simply get informations from one app, You can send a HTTPS POST request to `https://play.google.com/store/xhr/getdoc?authuser=0` with `ids=[APP_ID], xhr=1` as data where `[APP_ID]` is the ID from the app you want to get.

```
def request_app_data(app_id):
    url = 'https://play.google.com/store/xhr/getdoc?authuser=0'
    data = dict(ids=app_id, xhr=1)
    headers = {"accept-language": "en"} # google ignores this ._.

    r = requests.post(url, data=data, headers=headers, allow_redirects=False)
    r = json.loads(r.content[6:])
    return r
```

As a response You get a very unreadable JSON string. To make it more readable for yourself, You can use [this](http://json.parser.online.fr/) JSON parser. You have to remove the first chars `)]}'`. The JSON contains Array which are representing a tree.

Here is a listing of positions of all interesting informations
* **title**: `[0][2][0][8]`
* **description**: `[0][2][0][9]` or `[0][2][0][41]`
* **reviews**: `[0][2][0][22]`
* **rating**: `[0][2][0][23]` or `[0][2][0][16]`
* **permissions**: `[0][2][0][65]["42656262"][1]` ==> incomplete!!!
  * `[0][2][0][65]["42656262"][1][0]`
  * `[0][2][0][65]["42656262"][1][0][x][0]`
  * `[0][2][0][65]["42656262"][1][0][x][1][0][0]`
  * **permission-ids**: `[0][2][0][65]["42656262"][1][0][x][2]`
* **permissions**: `[0][2][0][65]["42656262"][23]` ==> complete!!!
  * **permission-ids**: `[0][2][0][65]["42656262"][23][0][x][2]`
* **other permissions**: `[0][2][0][65]["42656262"][23][1]` and `[0][2][0][65]["42656262"][23][2]`
* **min-downloads**: `[0][2][0][65]["42656262"][5]`
* **max-downloads**: `[0][2][0][65]["42656262"][6]`
* **costs**: `[0][2][0][13]`
* **images**: `[0][2][0][11]` # '[4, ' => app icon
* **category**: `[0][2][0][14]`
* **short description**: `[0][2][0][57]`
* **developer**: `[0][2][0][65]["42656262"][0]`
* **version**: `[0][2][0][65]["42656262"][7]`
* **min-android**: `[0][2][0][65]["42656262"][9]`
* **changelog**: `[0][2][0][65]["42656262"][11]`