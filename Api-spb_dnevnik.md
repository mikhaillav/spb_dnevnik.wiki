**Возвращаемые значения описаны в [документации](https://github.com/mikhaillav/spb_dnevnik/wiki/Api) апи**
***
#### Начало работы
```js
//импорт библиотеки
const dnevnik2 = require('spb_dnevnik')
let dnevnik = new dnevnik2
```

#### login()
```js
/**
 * Запрос на api/user/auth/login.
 * 
 * Вход в дневник, получение токена.
 * @param {String} email 
 * @param {String} password 
*/
dnevnik.login(email, password).then(() => {
   //код тута
})

//Важно: весь код должен быть выполнен внутри функции dnevnik.login, иначе будет ошибка авторизации 
```

#### get_journal_institution_related_jurisdiction_list()
```js
/**
 * Запрос на api/journal/institution/related-jurisdiction-list.
 * 
 * Возвращает информацию о районе.
 * @param {Number} p_page номер страницы
*/

dnevnik.get_journal_institution_related_jurisdiction_list(p_page).then(() => {
   //код тута
})
```

#### get_journal_institution_related_institution_list()
```js
/**
 * Запрос на api/journal/institution/related-institution-list.
 * 
 * Возвращает информацию о школе.
 * @param {Number} p_page номер страницы
 * @param {Number} p_jurisdictions айди района
*/
dnevnik.get_journal_institution_related_institution_list(p_page, p_jurisdictions).then(() => {
  //код тута
})
```

#### get_journal_group_related_group_list()
```js
/**
 * Запрос на api/journal/group/related-group-list.
 * 
 * Возвращает информацию о классе.
 * @param {Number} p_page номер страницы
 * @param {Number} p_jurisdictions айди района
 * @param {Number} p_institutions айди школы
*/
dnevnik.get_journal_group_related_group_list(p_page, p_jurisdictions, p_institutions).then(() => {
  //код тута
})
```

#### get_journal_person_related_person_list()
```js
/**
 * Запрос на api/journal/person/related-person-list.
 * 
 * Возвращает информацию о ученике.
 * @param {Number} p_page номер страницы
 * @param {Number} p_jurisdictions айди района
 * @param {Number} p_institutions айди школы
 * @param {Number} p_groups айди класса
*/
dnevnik.get_journal_person_related_person_list(p_page, p_jurisdictions, p_institutions, p_groups).then(() => {
  //код тута
})
```

#### get_journal_estimate_table()
```js
/**
 * Запрос на api/journal/estimate/table.
 * 
 * Возвращает информацю об оценках за период.
 * @param {Number} p_educations айди ученика
 * @param {String} p_date_from дата и время начала периода (DD.MM.YYYY HH:MM:SS)
 * @param {String} p_date_to дата и время конца периода (DD.MM.YYYY HH:MM:SS)
 * @param {Number} p_limit_ лимит оценок
 * @param {Number} p_page номер страницы
*/
dnevnik.get_journal_estimate_table(p_educations, p_date_from, p_date_to, p_limit, p_page).then(() => {
  //код тута
})
```

#### get_journal_lesson_list_by_education()
```js
/**
 * Запрос на api/journal/lesson/list-by-education.
 * 
 * Возвращает информацию о уроках за период.
 * @param {Number} p_page номер страницы
 * @param {String} p_datetime_from дата и время начала периода (DD.MM.YYYY HH:MM:SS)
 * @param {String} p_datetime_to дата и время конца периода (DD.MM.YYYY HH:MM:SS)
 * @param {Number} p_educations айди ученика
*/
dnevnik.get_journal_lesson_list_by_education(p_page, p_datetime_from, p_datetime_to, p_educations).then(() => {
  //код тута
})
```