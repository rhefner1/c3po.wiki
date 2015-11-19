Find the interactive console (for example, [https://c3po-bot.appspot.com/admin/interactive](https://c3po-bot.appspot.com/admin/interactive)) and paste the following code:

```
from c3po.db import settings
from c3po.db import groupme_conf
from c3po.db import weather_conf

groupmeconf = groupme_conf.GroupmeConf(group_id='GROUP_ID', bot_id='BOT_ID')

weatherconf = weather_conf.WeatherConf(api_key='WEATHER_API_KEY', latitude='35.7806', longitude='-78.6389')

s = settings.Settings(bot_id='c3potest', persona_name='beasts', provider_name='groupme', groupme_conf=groupmeconf, weather_conf=weatherconf)
s.put()
```

Ensure that you substitude `GROUP_ID`, `BOT_ID` and `WEATHER_API_KEY`.

Also, you can enter this into a cURL request (or Postman Chrome extension) to test the server:
```
{
    "created_at": 1447961565,
    "group_id": "GROUP_ID",
    "name": "Joe",
    "text": "c3po ping"
}
```