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
```
Возвращает json, там будет айди района, его название.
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
Возвращает json, там будет название школы, ее айди, номер района и тд.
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
Возвращает json, там будет айди класса, его номер и буква.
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
Возвращает json, там будет ФИО, айди ученика и тд.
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
Возвращает json, там будут оценки за уроки, коментарии к оценкам, айди уроков и тд.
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

## api/journal/teacher/list
**Информация об учителях**

Запрос
```
GET https://dnevnik2.petersburgedu.ru/api/journal/teacher/list?p_page=<p_page>&p_educations[]=<p_educations>
p_page - номер страницы
p_educations - айди ученика
```
Ответ
```
Возвращает json, там будут имена учителей, что они ведут, их айди и тд.
```

## api/journal/teacher/list
**Информация про ученика**

Запрос
```
GET https://dnevnik2.petersburgedu.ru/api/journal/person/related-child-list?p_page=<p_page>
p_page - номер страницы
```
Ответ
```
Возвращает json, там будет ФИО, айди ученика и тд.
```