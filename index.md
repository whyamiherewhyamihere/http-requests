# Протокол HTTP. Клиент-серверное взаимодействие

**Цель:** освоить формат HTTP-запросов/ответов и выполнить GET/POST запросы с помощью telnet/netcat, cURL и GUI-клиента (Postman).

---

## 1) GET-запрос через telnet

Подключение к серверу `httpbin.org` по HTTP (порт 80) и ручная отправка запроса `GET /get HTTP/1.1` с заголовком `Host`.  
В ответ получен статус `200 OK` и тело в формате JSON.

![Telnet GET](images/telnet-get.jpg)

---

## 2) POST-запрос через telnet

Подключение к `httpbin.org:80` и отправка `POST /post HTTP/1.1` с заголовками `Content-Type: application/json` и `Content-Length`.  
В ответ получен JSON, где сервер отображает принятые заголовки и тело запроса (поля `data`/`json`).

![Telnet POST](images/telnet-post.jpg)

---

## 3) GET-запрос через cURL

Отправка запроса через `curl` с выводом заголовков ответа (`-i`).  
Получен ответ `HTTP/1.1 200 OK` и JSON-данные.

![cURL GET](images/curl-get.jpg)

---

## 4) POST-запрос через cURL

Отправка POST-запроса через `curl` с JSON-телом (`Content-Type: application/json`).  
В ответе сервер вернул статус `200 OK` и распознал JSON (поле `json` содержит отправленные значения).

![cURL POST](images/curl-post.jpg)

---

## 5) GET-запрос к API Банка России через Postman

В Postman выполнен GET-запрос к API Банка России для получения динамики курса USD за период:  
`XML_dynamic.asp` с параметрами `date_req1`, `date_req2`, `VAL_NM_RQ=R01235`.  
Получен ответ `200 OK` и XML-документ `<ValCurs>`, содержащий записи `<Record Date="...">` со значениями курса (`<Value>`).

![CBR Postman](images/cbr-postman.jpg)

---

## Вывод
В ходе работы были выполнены GET и POST запросы разными инструментами (telnet, cURL, Postman). Получены и проанализированы HTTP-ответы (статус, заголовки, тело), а также выполнен запрос к API Банка России для получения курса валюты за заданный период.
