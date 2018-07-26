Article table

| id  | title | url | text |
| ------------- | ------------- |------------- | ------------- |
| [PK] serial  | varchar(255) | varchar(255) | text |
| 1 | Подгорная (Иркутская область) — Википедия | https://ru.wikipedia.org/wiki/%D0%9F%D0%BE%D0%B4%D0%B3%D0%BE%D1%80%D0%BD%D0%B0%D1%8F_(%D0%98%D1%80%D0%BA%D1%83%D1%82%D1%81%D0%BA%D0%B0%D1%8F_%D0%BE%D0%B1%D0%BB%D0%B0%D1%81%D1%82%D1%8C) | Подгорная — деревня в Зиминском районе Иркутской области России. Входит в состав Ухтуйского муниципального образования. |
| 2 | Ниобат натрия — Википедия | https://ru.wikipedia.org/wiki/%D0%9D%D0%B8%D0%BE%D0%B1%D0%B0%D1%82_%D0%BD%D0%B0%D1%82%D1%80%D0%B8%D1%8F | Ниобат натрия — неорганическое соединение, соль натрия и ниобиевой кислоты кислоты с формулой NaNbO3, кристаллы, не растворяется в воде. |

Meta table

| article_id | meta_key | value |
| ------------- | ------------- | ------------- |
| [FK] integer | varchar(255) | varchar(255) |
| 1 | pr | 100 |
| 1 | last_time_updated | 17:16, 5 июля 2018‎ |
| 1 | supercool_key | 203 |

Example:
```python
from database_binding import insert

class DBResponseProcessor(WikiResponseProcessor):
    def process(self, response, db=True):
        title = response.xpath('//title/text()').extract_first()
        url = response.url
        content = ''
        
        try:
            text = response.xpath(
                '//div[@class="mw-parser-output"]').extract()[0]
        except IndexError:
            return 0

        soup = BeautifulSoup(text, 'lxml')
        paragraph = soup.select('div.mw-parser-output > p')
        for p in paragraph:
            content += p.text
            if p.nextSibling.name != 'p':
                break

        insert(title=title, url=url, text=content)
```