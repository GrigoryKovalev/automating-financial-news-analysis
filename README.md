# Automating Financial News and Economic Indicator Analysis (RSS, API) — regexp and semantic highlighting

> [Автоматизация анализа финансовых новостей и экономических индикаторов (RSS, API) — regexp и семантическая подсветка](README.ru.md)&nbsp;↗
>
> 🔔 Public Telegram channel with financial news alerts [@GrigoryKovTradeNews](https://t.me/GrigoryKovTradeNews)&nbsp;↗.

- [My Approach](#my-approach)
- [Telegram Notifications, and the Tag and Trigger Map](#telegram-notifications-and-the-tag-and-trigger-map)
- [Economic Indicators](#economic-indicators)
- [Tags, Triggers, Exceptions and RSS URLs](#tags-triggers-exceptions-and-rss-urls)
- [Additional Sources](#additional-sources)

## My Approach

My approach involves curating financial news RSS feeds (RU/EN), filtering them using regular expressions (**tags** \+ *triggers* with EMOJIS \- ~~exclusions~~), highlighting matched tags (🛢️ **нефть**, 🟡 **золото**, 🛢️ **oil**, 🟡 **gold**, etc.) and triggers (🟰 *на фоне*, ⬆️ *растет*, 🤝 *переговоры*, 🟰 *amid*, ⬆️ *rises*, 🤝 *talks*, etc.) in news headlines, building a relationship map of tags and triggers with match counts, and sending notifications to a Telegram bot. **This allows me to effortlessly stay focused on all important events and fundamental factors, separating causes and facts from forecasts and expectations.**

![Automating Financial News and Economic Indicator Analysis (RSS, API) — regexp and semantic highlighting](images/my-approach.png)

1️⃣ First, news headlines are filtered by tags, for example, headlines containing the phrase "**Gold**" are selected.

2️⃣ Next, among the selected headlines, those containing a trigger or two unique tags are chosen, for example, "*Rally*" or "**Dollar**" and "**Gold**." In the web version, such headlines are highlighted in 🟦 blue, while the rest are in ⬛ black.

3️⃣ Finally, exclusions are applied, for example, headlines containing the phrases "forecast," "may/might," or a question mark "?" are excluded. I also exclude certain sources, such as news agencies that publish similar news headlines, and authors I do not read. By default, the web version displays news headlines without exclusions, but you can switch to a mode that shows excluded headlines. Such headlines are highlighted in ⬜ gray.

4️⃣ Matched tag and trigger phrases are highlighted in the headline text, and emojis are added, for example, "💲 **Dollar** and 🟡 **Gold** ⬆️ *Rally* on Risk Aversion 2026-12-03 23:33 © barchart.com, Rich Asplund." In the web version, clicking on a tag or trigger displays only the news containing that tag or trigger. The date and time of the last viewed headline are saved to separate new (- \- \- ✔️ \- \- \-) from already viewed headlines upon the next update.

5️⃣ And I send a notification to Telegram containing the news headlines with a link to the news itself. Data is updated every 6 minutes. At 00, 18, 30, and 48 minutes past the hour, notifications arrive with sound; at all other times, including the period from 21:00 to 09:00, all notifications arrive silently. The date and time of the last sent headline for each source are saved so that only new news headlines are received.

RSS feeds, tags, triggers, and exclusions are managed via the Telegram bot. Search phrases are separated by a vertical bar "\|". An asterisk "\*" at the end of a word means that any single letter or digit can be used in its place, while two asterisks mean any two letters or digits. For example: when specifying the phrase "газ\*\*", notifications will arrive only for headlines containing the words "газ \| газа \| газом" and other variations matching the pattern, excluding the exclusion phrases "газе \| город газ \| сектор газа". Emojis are separated from text by a space. For example:

* **tags**: 🟡 золот\*\* \| 🛢️ нефт\*\* \| ⛽ газ\*\* \| ⛽ Газпром\* \| 🛢️ Лукойл\* \| 🟡 Полюс\* \| 🏦 Сбер\* \| 🟡 Gold \| 🛢️ Oil \| ⛽️ Gas  
* *triggers*: 👉 ВОСА \| 👉 МСФО \| ⬆️ раст\*\* \| ⬇️ пада\*\* \| 🔥 эскалац\*\* \| 🟰 на фоне \| 🟰 из\-за \| 🟰 после \| ⬆️ rise\* \| ⬇️ fall\*\*\* \| 🔥 escalat\*\*\* \| 🟰 amid \| 🟰 as \| 🟰 after  
* ~~exclusions~~: прогноз\*\* \| ? \| могут \| газе \| город газ \| сектор газа \| soybean\*

Lists of tags, triggers, and exclusions are converted into regular expressions (regexp) without emojis; case is ignored, and repeated spaces are replaced with a single one. Emojis are stored separately in a pattern-to-emoji lookup array. For example:

* **tags**: `\b(золот(\S){0,1}(\S){0,1}|нефт(\S){0,1}(\S){0,1}|газ(\S){0,1}(\S){0,1}|Газпром(\S){0,1}|Лукойл(\S){0,1}|Полюс(\S){0,1}|Сбер(\S){0,1}|Gold|Oil|Gas)\b`
* **triggers**: `\b(ВОСА|МСФО|раст(\S){0,1}(\S){0,1}|пада(\S){0,1}(\S){0,1}|эскалац(\S){0,1}(\S){0,1}|на\sфоне|из\-за|после|rise(\S){0,1}|fall(\S){0,1}(\S){0,1}(\S){0,1}|escalat(\S){0,1}(\S){0,1}(\S){0,1}|amid|as|after)\b`
* **exclusions**: `\b(прогноз(\S){0,1}(\S){0,1}|могут|газе|город\sгаз|сектор\sгаза|soybean(\S){0,1})\b`

By default, the web version displays matched tags in Russian and English, along with all their corresponding 📌 triggers grouped by emoji. You can also switch to displaying each individual trigger with text by enabling the headline display mode (by clicking 📌) containing a trigger or two unique tags. In the search bar, while the cursor is not placed in it, all tags grouped by emoji are displayed. Tags and triggers are sorted by the number of matched occurrences (from highest to lowest). For example, when clicking on the tag "🛢️ нефт\*\* (4)", headlines will first be displayed for all tags "🛢️ нефт\*\* (4)", "🛢️ Crude (2)", "🛢️ Oil (2)" of the "🛢️" group and their corresponding triggers "⬇️ снизил\*\*\* (1)", "⬆️ раст\*\* (1)", "🔄 retreat (1)". Only upon a second click will headlines strictly for the tag "🛢️ нефт\*\* (4)" and its corresponding triggers be displayed. The same happens when clicking on a trigger.

🕒 By default, the number of tags and triggers is counted for the current day (up to 4:00 AM the following day), or, starting from 6:00 PM on Sunday, for the weekend. In the web version, intervals can be changed manually, including: 1 h, 4 h, 48 h. An RSS data cache is kept for 48 hours because some sources do not retain history for more than a few hours. Duplicate headlines from the same source with the same date and time are hidden.

Two opposing events often collide in a single headline, for example: "💲 **Dollar** ⬆️ *Rallies* and 🟡 **Gold** ⬇️ *Slumps* as **Yields** ⬆️ *Climb*". To avoid linking gold's drop to the dollar, I split the headline into semantic clauses by punctuation marks (comma, period, semicolon, \!, ?) and conjunctions of cause or contrast (as, on, amid, after, following, and, на фоне, из\-за, после, и). For example: "💲 **Dollar** ⬆️ *Rallies*", "🟡 **Gold** ⬇️ *Slumps*", "Yields ⬆️ *Climb*".

Then, for each part of the headline, the presence of a tag and a trigger "💲 **Dollar** ⬆️ *Rallies"* is checked, if they are found together or only a tag is found, triggers and tags from other parts of the headline where there is also a tag and a trigger "🟡 **Gold** ⬇️ *Slumps"* are no longer linked to them, but a trigger from that part of the headline where there is no tag "Yields ⬆️ *Climb"* will be linked to the tag. As a result, it will turn out, for example, that two triggers "⬇️ *Slumps*" and "⬆️ *Climb*" will be linked to the tag "🟡 **Gold**", but if a new tag "💲 **Yields**" is added, then the trigger "⬆️ *Climb"* will be linked only to it. Exceptions are cases if (comma, and, и) is used as a separator, for example, in the headline "Т-Инвестиции назвали 🛢️ **Лукойл**, 🛢️ **Транснефть** и ⛽️ **НОВАТЭК** топ-3 акциями нефтегаза с потенциалом ⬆️ *роста* до 64%" (T-Investments has named 🛢️ **Lukoil**, 🛢️ **Transneft**, and ⛽️ **NOVATEK** as the top 3 oil and gas stocks, with an ⬆️ *upside* potential of up to 64%) — the trigger ⬆️ will be linked to each tag.

Separately, I use triggers indicating event context: "🟰 на фоне", "🟰 из\-за", "🟰 после", "🟰 ожидании" (в ожидании, на ожидании), as well as English variants "🟰 as", "🟰 amid", "🟰 after", "🟰 following", "🟰 ahead of". They allow highlighting headlines that contain indications of causes and circumstances of events, preceding events, and expectations of upcoming events. Such triggers can be used to separately view the corresponding headlines.

## Telegram Notifications, and the Tag and Trigger Map

![Automating Financial News Analysis — Telegram Notifications and Tag and Trigger Map](images/telegram-notifications-and-tag-and-trigger-map.png)

Notifications in the Telegram bot also contain a list of tags found in the notification's headlines, and all corresponding triggers grouped by emoji. Also, as the first trigger for a tag, the daily bar percentage change for the corresponding instrument is displayed: "🟢 GOLD (+2.2%)", where the 🟢 symbol means the bar's closing price is above its midpoint; otherwise, "🔴 PLT (+1.9%)" is displayed. For example: 🏦 Nvidia\* (6) • 🔴 SPYF (-1%) • 🟰 (2) • 🎯 (2) • ⬇️ (1).

Links between tickers and tags or tag groups are configured in the Telegram bot. Tickers for the TradingView widget are also configured there — a 5-minute real-time chart with daily percentage change displayed at the bottom of the web page. The widget contains only tickers for matched tags or tag groups, sorted by the number of matched occurrences (from highest to lowest).

💬 In the web version, you can enable the map view mode — which shows all matched tickers with their daily percentage change, tags, and associated triggers.  
If I haven't followed the news for a long time (for example, half a day), I follow the (✨ Summary) link to a Google AI prompt included in every news notification in the Telegram bot. The prompt specifies analyzing the news headlines at the link, creating a summary and a sentiment table, and checking which news did not make it into the RSS feed. This way, I quickly focus on the news background.

## Economic Indicators

![Automating Economic Indicator Analysis (RSS, API)](images/economic-indicators.png)

To retrieve economic indicator data, I use several sources:

* [Myfxbook RSS](https://www.myfxbook.com/rss) — contains actual values and forecasts, though a Cloudflare human verification check occasionally appears.  
* [TradingView webhooks](https://www.tradingview.com/support/solutions/43000529348-how-to-configure-webhook-alerts/) — triggered upon receiving an alert on a 15-minute bar in a custom indicator that pulls economic indicator data. This requires a paid subscription. There are delays when updating actual values, though previous values can be retrieved for any period. An example of retrieving economic indicator data and CFTC reports can be seen in my open-source [ACS indicator](https://www.tradingview.com/script/XVTv4vxn-automatic-comparison-of-symbols-depending-on-custom-list/).  
* [CSV from ForexFactory](http://forexfactory.com) — weekly export of forecasts and previous values.  
* APIs for US data: [EIA](https://www.eia.gov/opendata/documentation.php) — for oil and gas inventories; [FRED](https://fred.stlouisfed.org/docs/api/fred/?ref=free-for-dev.com) — for all other indicators, except data from ISM (Manufacturing PMI/Prices, Services PMI/Prices) and CB (Consumer Confidence).  
* China data API — [ChinaData](https://chinadata.live/api-docs/);  
* Russia data API — [Roschart](https://roschart.ru/docs).

Forecasts and previous values are used for display in the news feed on the release day of the corresponding indicator. Actual values of economic indicators are grouped into interconnected chains on a separate web page. Depending on the latest value and the forecast or previous value, growth or decline is highlighted using arrow symbols ⬆️/⬇️/➡️. Indicator names are highlighted in 🟩 green or 🟥 red depending on settings (similar to my open-source ACS indicator on TradingView), and those updated this month are underlined. Notifications about the publication of new economic indicator values are sent to Telegram.

I also track the Geopolitical Risk Index (GPR Index). I retrieve the latest data from the file [ai\_gpr\_data\_daily.csv](https://www.matteoiacoviello.com/ai_gpr.html#downloads) and divide it into several geopolitical tension levels:

* For GPR\_AI: 😱 \> 500; 😫 \> 400; ☹️ \> 250; 😐 \> 120; 😎 \<= 120\.  
* For GPR\_OIL: 😱 \> 1600; 😫 \> 1000; ☹️ \> 700; 😐 \> 300; 😎 \<= 300\.

I display the GPR\_AI emoji in the news feed "😐 E-indicators", while detailed values can be viewed on the indicators page. When the level changes, I send a Telegram notification.

## Tags, Triggers, Exceptions and RSS URLs

- [Tags](#tags)
- [Triggers](#triggers)
- [Groups by Emoji](#groups-by-emoji)
  - [Tags groups](#tags-groups)
  - [Triggers groups](#triggers-groups)
- [Exceptions](#exceptions)
- [RSS URLs](#rss-urls)

### Tags

🟡 золот** | 🔋 мед* | 🚗 паллади* | 🚗 платин* | 🛢️ нефт** | 🛢️ НПЗ | 🛢️ ОПЕК | ⛽️ газ** | ⛽️ СПГ | 💲 курс доллара | 💲 индекс доллара | 💲 валютн*** | ☕️ кофе | 🍫 какао | 🌱 сахар* | 🌾 пшениц** | 🪙 ЦБ | 🪙 О чем говорят тренды | 🪙 Инфляционные ожидания | 🪙 денежные агрегаты | 🪙 ключев** ставк* | 🪙 индекс* потребительских цен | 🪙 ОФЗ | 🪙 налоговы* период** | 🪙 ликвидност* банковск**** | 🔉 пресс-конференци* | 🏦 Уолл-стрит | 🇺🇸 США | 🇺🇸 Трамп** | 🔒 санкци* | 🇨🇳 Кита** | 🇮🇷 Иран** | 🤝 переговор** | 🇺🇸 Уиткофф**

🌐 БРИКС | 🇷🇺 Песков** | 🇷🇺 Совбез* | 🇷🇺 спецоперац** | 🏛️ мосбирж* | 🏛️ московск** бирж* | 🏛️ IMOEX* | 💎 Алрос* | ✈️ Аэрофлот** | ⛽️ Газпром* | 🛢️ Лукойл* | ⛽️ Новатэк* | 🛢️ Роснефт* | 🚢 Совкомфлот* | 🛢️ Сургутнефтегаз* | 🛢️ Татнефт* | 🛠 НЛМК* | 🛠 Норникел* | 🛠 Северстал* | 🟡 Полюс* | 🪙 Сбер* | 🪙 Т-Техно***** | 🧪 ФосАгро | 👥 Хэдхантер* | 💻 Яндекс*

🟡 Gold | 🔋 Copper | 🚗 Palladium | 🚗 Platinum | 🛢️ Oil | 🛢️ Crude | 🛢️ OPEC | ⛽️ Gas | ⛽️ NatGas | ⛽️ LNG | ⛽️ Pipeline | 💲 dollar* | 💲 yields | ☕️ Coffee | 🍫 Cocoa | 🌱 Sugar | 🌾 Wheat | 🏦 S&P 500 | 🏦 Nasdaq | 🏦 Wall Street | 🏦 Nvidia* | 🏦 Microsoft* | 🏦 Apple* | 📟 Tech | 📟 Chip* | 🇺🇸 Trump** | 🔒 Sanction** | 🇮🇷 Iran | 🇮🇷 Hormuz | 🔋 Panama | 📟 Taiwan | 🇧🇷 Brazilian real | 🤝 talks | 🤝 negotiati** | 🌐 BRICS | 🇷🇺 Russia* | 🇺🇸 Witkoff*

### Triggers

👉 совет** директоров | 👉 собрание* акционеров | 👉 ВОСА | 👉 МСФО | 👉 РСБУ | 👉 дивиденд** | 👉 байбэк | 👉 допэмисси* | 👉 сплит | ❗️дефолт* | ❗️делистинг

🔥 эскалац** | 🔥 вторжени* | 🔥 столкновени* | 🔥 напряжен*** | 🥊 прорыв | 💣 удар* | 💣 атак* | 💣 обстрел | 💣 бомбардировк* | 💣 ракетн** | ⚠️ угроз*

⬆️ раст** | ⬆️ рост* | ⬆️ вырос** | ⬆️ взлет*** | ⬆️ поднял** | ⬆️ достигнул* | ⬆️ превысил* | 🔺 максимум** | 🔺 на пике | ➕ прибавил* | ➕ увеличил** 

⬇️ пада** | ⬇️ упал* | ⬇️ просел* | ⬇️ снизил*** | ⬇️ обвал | ⬇️ обвалил*** | ⬇️ рухнул* | ⬇️ потерял* | ⬇️ дешеве** | ⬇️ распродаж* | 🔻 минимум** | ➖ сократил*

🔄 отыграл** | 🔄 отскок | 🔄 отскочил* | 🔄 отступил* | 👀 заметно | 👍 успешн** | 💪 сильно | 🤝 сделк** | ⚡️ резко | ⚡️ стремительн** | ⚡️ обвальн** | 📉 коррекц** | 🟰 на фоне | 🟰 из-за | 🟰 после | 🟰 ожидании

🪙 Инфляционные ожидания | 🪙 денежные агрегаты | 🪙 индекс* потребительских цен

👉 buyback | 👉 dividend*

🔥 escalat*** | 💣 attack*** | 💣 shelling

⚠️ force majeure | ⚠️ alarm* | ⚠️ strik*** | 🧨 explosion* | 🧨 explode* | 🧯 fires | 🛑 halt*** | 🚫 shut*** | 🚫 shutdown* | 🪫 outage* | 🧊 freez*** | 🧊 froze | 🥶 chill* | 🥶 cold* | 🥶 cooler | 🥶 frigid | 🥶 Polar | ☁️ La Nina | 🌤️ El Nino | 🌤️ warm* | 🌡️ weather* | 🌪️ hurricane* | 🌊 storm*

🪾 drought | 🍂 deficit | 🍂 shortage* | 🍂 yield cut | 🌿 harvest delay* | 🦠 crop disease* | 💦 flood* | ❄️ frost* | ☀️ heatwave*

⬆️ soar*** | ⬆️ rally | ⬆️ rallies | ⬆️ rise* | ⬆️ rising | ⬆️ rose | ⬆️ jump*** | ⬆️ climb* | ⬆️ gain*** | ⬆️ advance* | ⬆️ notch | ⬆️ pop* | ⬆️ spike* | ⬆️ lift* | ⬆️ higher | ➕ boost***

⬇️ fall*** | ⬇️ fell | ⬇️ drop*** | ⬇️ dropping | ⬇️ plung*** | ⬇️ slump*** | ⬇️ crash*** | ⬇️ slid*** | ⬇️ shed*** | ⬇️ shedding | ⬇️ tumbl*** | ⬇️ sink*** | ⬇️ sank | ⬇️ sunk | ⬇️ sell*** | ⬇️ sold | ⬇️ dip*** | ⬇️ dipping | ⬇️ declin*** | ⬇️ deepen*** | ⬇️ lose* | ⬇️ losing | ⬇️ lost | ⬇️ slip** | ⬇️ slipping | ⬇️ sag** | ⬇️ lower | ➖ trim* | ➖ trimming | ➖ cut* | ➖ cutting

🔄 rebound* | 🔄 ease** | 🔄 easing | 🔄 recovery | 🔄 reverse*** | 🔄 u-turn | 🔄 retreat | 🎯 hit | 🎯 hits | 🤝 agree* | 🤝 agreement | 🤝 deal*** | ⚡️ surge | ⚡️ sharply | ⚡️ surpris*** | ⚡️ unexpect*** | 📉 correction | 🟰 as | 🟰 amid | 🟰 after | 🟰 following | 🟰 ahead of

### Groups by Emoji

#### Tags groups

🟡 золот** | Полюс* | Gold

🔋 мед* | Copper | Panama

🚗 паллади* | платин* | Palladium | Platinum

🛢️ нефт** | НПЗ | ОПЕК | Лукойл* | Роснефт* | Сургутнефтегаз* | Татнефт* | Oil | Crude | OPEC

⛽️ газ** | СПГ | Газпром* | Новатэк* | Gas | NatGas | LNG | Pipeline

💲 курс доллара | индекс доллара | валютн*** | dollar* | yields

☕️ кофе | Coffee

🍫 какао | Cocoa

🌱 сахар* | Sugar

🌾 пшениц** | Wheat

🪙 ЦБ | О чем говорят тренды | Инфляционные ожидания | денежные агрегаты | ключев** ставк* | индекс* потребительских цен | ОФЗ | налоговы* период** | ликвидност* банковск**** | Сбер* | Т-Техно*****

🔉 пресс-конференци*

🏦 Уолл-стрит | S&P 500 | Nasdaq | Wall Street | Nvidia* | Microsoft* | Apple*

🇺🇸 США | Трамп** | Уиткофф** | Trump** | Witkoff*

🔒 санкци* | Sanction**

🇨🇳 Кита**

🇮🇷 Иран** | Iran | Hormuz

🤝 переговор** | talks | negotiati**

🌐 БРИКС | BRICS

🇷🇺 Песков** | Совбез* | спецоперац** | Russia*

🏛️ мосбирж* | московск** бирж* | IMOEX*

💎 Алрос*

✈️ Аэрофлот**

🚢 Совкомфлот*

🛠 НЛМК* | Норникел* | Северстал*

🧪 ФосАгро

👥 Хэдхантер*

💻 Яндекс*

📟 Tech | Chip* | Taiwan

🇧🇷 Brazilian real

#### Triggers groups

👉 совет** директоров | собрание* акционеров | ВОСА | МСФО | РСБУ | дивиденд** | байбэк | допэмисси* | сплит | buyback | dividend*

❗️дефолт* | делистинг

🔥 эскалац** | вторжени* | столкновени* | напряжен*** | escalat***

🥊 прорыв

💣 удар* | атак* | обстрел | бомбардировк* | ракетн** | attack*** | shelling

⚠️ угроз* | force majeure | alarm* | strik***

⬆️ раст** | рост* | вырос** | взлет*** | поднял** | достигнул* | превысил* | soar*** | rally | rallies | rise* | rising | rose | jump*** | climb* | gain*** | advance* | notch | pop* | spike* | lift* | higher

🔺 максимум** | на пике

➕ прибавил* | увеличил** | boost***

⬇️ пада** | упал* | просел* | снизил*** | обвал | обвалил*** | рухнул* | потерял* | дешеве** | распродаж* | fall*** | fell | drop*** | dropping | plung*** | slump*** | crash*** | slid*** | shed*** | shedding | tumbl*** | sink*** | sank | sunk | sell*** | sold | dip*** | dipping | declin*** | deepen*** | lose* | losing | lost | slip** | slipping | sag** | lower

🔻 минимум**

➖ сократил* | trim* | trimming | cut* | cutting

🔄 отыграл** | отскок | отскочил* | отступил* | rebound* | ease** | easing | recovery | reverse*** | u-turn | retreat

👀 заметно

👍 успешн**

💪 сильно

🤝 сделк** | agree* | agreement | deal***

⚡️ резко | стремительн** | обвальн** | surge | sharply | surpris*** | unexpect***

📉 коррекц** | correction

🟰 на фоне | из-за | после | ожидании | as | amid | after | following | ahead of

🪙 Инфляционные ожидания | денежные агрегаты | индекс* потребительских цен

🧨 explosion* | explode*

🧯 fires

🛑 halt***

🚫 shut*** | shutdown*

🪫 outage*

🧊 freez*** | froze

🥶 chill* | cold* | cooler | frigid | Polar

☁️ La Nina

🌤️ El Nino | warm*

🌡️ weather*

🌪️ hurricane*

🌊 storm*

🪾 drought

🍂 deficit | shortage* | yield cut

🌿 harvest delay*

🦠 crop disease*

💦 flood*

❄️ frost*

☀️ heatwave*

🎯 hit | hits

### Exceptions

обзор** | прогноз** | ? | могут | может | есть ли | допуска** | счита** | дума** | оценил* | высмеял* | обвинил* | просил*

газе | город* газ* | сектор** газ*

interfax.ru | rbc.ru | ria.ru | russiatoday.ru | tass.ru

blue-chip* | soybean*

### RSS URLs

https://rosstat.gov.ru/central-news/rss  
https://cbr.ru/rss/RssNews  
https://cbr.ru/rss/RssPress  
https://cbr.ru/rss/eventrss  
https://smart-lab.ru/news/rss/  
https://www.finam.ru/analysis/conews/rsspoint  
https://www.finam.ru/analysis/nslent/rsspoint/  
https://www.finam.ru/international/advanced/rsspoint  
https://ru.investing.com/rss/news_285.rss    
https://russiatoday.ru/rss  
https://ria.ru/export/rss2/archive/index.xml#РИА  
https://tass.ru/rss/v2.xml#ТАСС  
https://www.interfax.ru/rss.asp#Интерфакс  
https://rssexport.rbc.ru/rbcnews/news/30/full.rss#РБК  
https://cms.zerohedge.com/fullrss2.xml  
https://www.barchart.com/news/authors/rss  
https://www.investing.com/rss/news_285.rss   
https://www.myfxbook.com/rss/forex-economic-calendar-events#calenda
## Additional Sources

I also use the following sources for manual review or to receive email newsletters, which I forward to my Telegram bot:

- 🏦 [cnbc.com/cnbc-live](https://www.cnbc.com/cnbc-live/) — for example, I reading comments during the 🔉 Fed press conference.
- 🍫 [cropgpt.ai/crop-data/cocoa](https://cropgpt.ai/crop-data/cocoa/overview)
- ☕ [cropgpt.ai/crop-data/coffee](https://cropgpt.ai/crop-data/coffee/overview)
- 🌾 [cropgpt.ai/crop-data/wheat](https://cropgpt.ai/crop-data/wheat/overview)
- 🌾 [sovecon.ru](https://sovecon.ru/blog/)
- 🌡️ [tropicaltidbits.com/analysis/models](https://www.tropicaltidbits.com/analysis/models/?model=gfs&region=us&pkg=T2ma&fh=384) — for example, I look at weather forecasts in the U.S. to identify temperature anomalies when analyzing ⛽️ natural gas (Henry Hub) futures.
