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