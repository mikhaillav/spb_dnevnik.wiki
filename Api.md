## api/user/auth/login 
**Логин в дневнике**

Запрос
```
POST https://dnevnik2.petersburgedu.ru/api/user/auth/login
{
      type: "email",
      login: email,
      password: password,
      activation_code: null,
      _isEmpty: false
}
```
Ответ
```json
{"data":{ "token":"ваш токен будет тут"},"validations":[],"messages":[],"debug":[]}
```
*Токен надо указывать в заголовках, иначе доступ к апи вам закрыт*

*"Cookie": "X-JWT-Token=<токен>"*

## api/journal/institution/related-jurisdiction-list 
**Информация про район**

Запрос
```
GET https://dnevnik2.petersburgedu.ru/api/journal/institution/related-jurisdiction-list?p_page=<p_page>
p_page - номер страницы
```
Ответ
```json
{"data":{"items":[{"id":15,"code":"15","name":"Приморский"}],"before":1,"current":1,"last":1,"next":1,"total_pages":1,"total_items":1},"validations":[],"messages":[],"debug":[]}
```

## api/journal/institution/related-institution-list
**Информация про школу**

Запрос
```
GET https://dnevnik2.petersburgedu.ru/api/journal/institution/related-institution-list?p_page=<p_page>&p_jurisdictions[]=<p_jurisdictions>
p_page - номер страницы
p_jurisdictions - айди района
```
Ответ
```
Вернет json, в нем будет название школы, ее айди, номер района и тд
```

## api/journal/group/related-group-list
**Информация про класс**

Запрос
```
GET https://dnevnik2.petersburgedu.ru/api/journal/group/related-group-list?p_page=<p_page>&p_jurisdictions[]=<p_jurisdictions>&p_institutions[]=<p_institutions>
p_page - номер страницы
p_jurisdictions - айди района
p_institutions - айди школы
```
Ответ
```
{"data":{"items":[{"id":63319,"code":null,"name":"7 В"}],"before":1,"current":1,"last":1,"next":1,"total_pages":1,"total_items":1},"validations":[],"messages":[],"debug":[]}
```

## api/journal/person/related-person-list
**Информация про ученика**

Запрос
```
GET https://dnevnik2.petersburgedu.ru/api/journal/person/related-person-list?p_page=<p_page>&p_jurisdictions[]=<p_jurisdictions>&p_institutions[]=<p_institutions>&p_groups[]=$<p_groups>
p_page - номер страницы
p_jurisdictions - айди района
p_institutions - айди школы
p_groups - айди класса
```
Ответ
```
Возвращает json, там будет ФИО, айди ученика и другая полезная инфа.
```

## api/journal/group/related-group-list
**Информация про оценки за период**

Запрос
```
GET https://dnevnik2.petersburgedu.ru/api/journal/estimate/table?p_educations[]=<p_educations>&p_date_from=<p_date_from>&p_date_to=<p_date_to>&p_limit=<p_limit>&p_page=<p_page>
p_educations - айди ученика
p_date_from - дата и время начала периода (DD.MM.YYYY HH:MM:SS)
p_date_to - дата и время конца периода (DD.MM.YYYY HH:MM:SS)
p_limit - лимит оценок
p_page - номер страницы
```
Ответ
```
{"data":{"items":[{"id":2136245549,"education_id":130096,"lesson_id":131063807,"subject_id":8156,"subject_name":"Обществознание","date":"01.03.2023","estimate_value_code":"5\/5","estimate_value_name":"5","estimate_type_code":"1058","estimate_type_name":"Работа на уроке","estimate_comment":"сверг режим, установил свою диктатуру, молодетс"}],"before":1,"current":1,"last":3,"next":2,"total_pages":3,"total_items":3},"validations":[],"messages":[],"debug":[]}
```

## api/journal/lesson/list-by-education
**Информация об уроках за период**

Запрос
```
GET https://dnevnik2.petersburgedu.ru/api/journal/lesson/list-by-education?p_page=<p_page>&p_datetime_from=<p_datetime_from>&p_datetime_to=<p_datetime_to>&p_educations[]=<p_educations>
p_page - номер страницы
p_datetime_from - дата и время начала периода (DD.MM.YYYY HH:MM:SS)
p_datetime_to - дата и время конца периода (DD.MM.YYYY HH:MM:SS)
p_educations - айди ученика
```
Ответ
```
Возвращает json, там будут уроки, темы, оценки, время проведения, домашка на следущий урок и тд.
```
