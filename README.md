<!--
Бланк звіту до лабораторної роботи «TLS та сертифікати».
Скопіювати цей файл у власний публічний репозиторій звіту як README.md і заповнити.
Вивід команд вставляти текстом у блоки коду, а не знімками екрана.
Порожні поля не допускаються: якщо щось не вдалося, записати, що саме і чому.
-->

# Лабораторна робота 2. TLS та сертифікати

| Поле | Значення |
|---|---|
| ПІБ | Кіріяк Павло Олександрович|
| Група | 1 |
| Ідентифікатор | se-1-05 |
| Дата виконання | 26.11.2026 |
| Середовище | GitHub Codespaces |
| Версія OpenSSL | OpenSSL 3.0.13 30 Jan 2024 (Library: OpenSSL 3.0.13 30 Jan 2024) |

## Параметри варіанта

<!-- Переписати з картки stand/cards/<id>.md. -->

| Параметр | Значення |
|---|---|
| Віддалений сервер | edge.se-1-05.lab |
| Імена для сертифіката | www.se-1-05.lab, wiki.se-1-05.lab |
| Ваш сервер (IP) | 10.53.1.1 |

<!-- Якщо стенд перезапускався під час роботи, вказати, після якого завдання. -->

## Завдання 1. HTTP і HTTPS у дампі трафіку

Вивід кроку 1.1:

```text
10:59:33.051184 IP 10.53.1.1.54214 > 10.53.0.80.80: Flags [P.], seq 1:80, ack 1, win 502, options [nop,nop,TS val 1158145484 ecr 90956083], length 79: HTTP: GET / HTTP/1.1
E....k.3GET / HTTP/1.1
Host: edge.se-1-05.lab
server: web
Host: edge.se-1-05.lab
```

Вивід кроку 1.2:

```text
0
1
```

| Що шукали в дампі | HTTP | HTTPS |
|---|---|---|
| Рядок запиту GET / | Є | Немає |
| Заголовок Host | Є | Не видно |
| Тіло відповіді (server: web) | Є | Не видно |
| Кількість входжень імені сервера | 2 | 1 |

1. Ім'я сервера передається в повідомленні ClientHello у розширенні SNI.

2. Для HTTP поле SNI порожнє, оскільки TLS не використовується. Для HTTPS ім'я сервера передається під час рукостискання TLS.

3. Версію HTTP визначило розширення ALPN. Клієнт і сервер узгодили використання HTTP/2.

При HTTP дані передаються у відкритому вигляді, а при HTTPS захищені шифруванням TLS 1.3.

Для HTTP захоплено 10 пакетів, для HTTPS — 21 пакет. Ядром не відкинуто жодного пакета.

## Завдання 2. Рукостискання по записах

Вивід кроку 2.1 (TLS 1.3):

```text
Sent Record
  Content Type = Handshake (22)
    ClientHello, Length=327
Received Record
  Content Type = Handshake (22)
    ServerHello, Length=118
Received Record
  Content Type = ChangeCipherSpec (20)
Received Record
  Content Type = ApplicationData (23)
  Inner Content Type = Handshake (22)
    EncryptedExtensions, Length=15
Received Record
  Content Type = ApplicationData (23)
  Inner Content Type = Handshake (22)
    Certificate, Length=981
Received Record
  Content Type = ApplicationData (23)
  Inner Content Type = Handshake (22)
    CertificateVerify, Length=74
Received Record
  Content Type = ApplicationData (23)
  Inner Content Type = Handshake (22)
    Finished, Length=48
Sent Record
  Content Type = ChangeCipherSpec (20)
Sent Record
  Content Type = ApplicationData (23)
  Inner Content Type = Handshake (22)
    Finished, Length=48
New, TLSv1.3, Cipher is TLS_AES_256_GCM_SHA384
ALPN protocol: h2
Verify return code: 0 (ok)
Sent Record
  Content Type = ApplicationData (23)
  Inner Content Type = Alert (21)
```

Вивід кроку 2.2 (TLS 1.2):

```text
Sent Record
  Content Type = Handshake (22)
    ClientHello, Length=222
Received Record
  Content Type = Handshake (22)
    ServerHello, Length=74
Received Record
  Content Type = Handshake (22)
    Certificate, Length=976
Received Record
  Content Type = Handshake (22)
    ServerKeyExchange, Length=111
Received Record
  Content Type = Handshake (22)
    ServerHelloDone, Length=0
Sent Record
  Content Type = Handshake (22)
    ClientKeyExchange, Length=33
Sent Record
  Content Type = ChangeCipherSpec (20)
Sent Record
  Content Type = Handshake (22)
    Finished, Length=12
Received Record
  Content Type = Handshake (22)
    NewSessionTicket, Length=214
Received Record
  Content Type = ChangeCipherSpec (20)
Received Record
  Content Type = Handshake (22)
    Finished, Length=12
New, TLSv1.2, Cipher is ECDHE-ECDSA-AES256-GCM-SHA384
ALPN protocol: h2
    Verify return code: 0 (ok)
Received Record
  Content Type = ApplicationData (23)
Sent Record
  Content Type = Alert (21)
```

| № | Напрям | Content Type | Inner Content Type | Повідомлення | Length |
|---|---|---|---|---|---|
| 1 | К→С | Handshake (22) | — | ClientHello | 327 |
| 2 | С→К | Handshake (22) | — | ServerHello | 118 |
| 3 | С→К | ChangeCipherSpec (20) | — | ChangeCipherSpec | — |
| 4 | С→К | ApplicationData (23) | Handshake (22) | EncryptedExtensions | 15 |
| 5 | С→К | ApplicationData (23) | Handshake (22) | Certificate | 981 |
| 6 | С→К | ApplicationData (23) | Handshake (22) | CertificateVerify | 74 |
| 7 | С→К | ApplicationData (23) | Handshake (22) | Finished | 48 |
| 8 | К→С | ChangeCipherSpec (20) | — | ChangeCipherSpec | — |
| 9 | К→С | ApplicationData (23) | Handshake (22) | Finished | 48 |
| 10 | К→С | ApplicationData (23) | Alert (21) | Alert | — |

Вивід кроків 2.3 і 2.4:

```text
extension_type=server_name(0), length=21
          0000 - 00 13 00 00 10 65 64 67-65 2e 73 65 2d 31 2d   .....edge.se-1-
          000f - 30 35 2e 6c 61 62                              05.lab
        extension_type=ec_point_formats(11), length=4
TLS 1.3: 0
TLS 1.2: 2
```

| Показник | TLS 1.3 | TLS 1.2 |
|---|---|---|
| Довжина ClientHello, байт | 327 | 222 |
| Номер першого запису, тип якого спостерігач не бачить | 4 | Тип запису залишається видимим |
| Кількість RTT від ClientHello до першого HTTP-запиту | 1 | 2 |
| Чи видно сертифікат у дампі | Ні (0) | Так (2) |
| Обраний протокол ALPN | h2 | h2 |

1. Шифрування починається з четвертого запису. У виводі видно Content Type = ApplicationData (23), а справжній внутрішній тип Handshake (22) прихований від стороннього спостерігача.

2. ClientHello у TLS 1.3 довший через додаткові розширення. Розширення key_share передає параметри обміну ключами одразу, що скорочує рукостискання на один RTT.

3. Довжина server_name складається з 2 байтів довжини списку, 1 байта типу імені, 2 байтів довжини імені та самого імені. Для edge.se-1-05.lab це 2 + 1 + 2 + 16 = 21 байт.

4. ChangeCipherSpec у TLS 1.3 використовується для сумісності зі старим мережевим обладнанням. Він не змінює стан шифрування.

Висновок: TLS 1.3 забезпечує швидше рукостискання та приховує сертифікат сервера від стороннього спостерігача. В обох версіях обрано HTTP/2 через ALPN, а перевірка сертифіката завершилася успішно.

## Завдання 3. Сертифікат для власного сервера

Вивід кроків 3.1 і 3.2:

```text
Збережено /lab/tls/acme-root.crt
subject=CN = Pebble Root CA 11477e
notBefore=Nov 26 15:27:43 2026 GMT
notAfter=Nov 26 15:27:43 2056 GMT

curl: (60) SSL certificate problem: self-signed certificate
```

Вивід кроку 3.3 (вибрані рядки lego та результат журналу nginx):

```text
[wiki.se-1-05.lab] The server validated our request
[www.se-1-05.lab] The server validated our request
[www.se-1-05.lab, wiki.se-1-05.lab] acme: Validations succeeded; requesting certificates
[www.se-1-05.lab] Server responded with a certificate.
```

У журналі nginx зафіксовано шість HTTP-запитів від
10.53.0.10 до /.well-known/acme-challenge/.
Усі запити отримали статус HTTP 200.
Рядки журналу наведено в узагальненому вигляді.

Вивід кроку 3.4:

```text
subject=CN = www.se-1-05.lab
issuer=CN = Pebble Intermediate CA 1d39db
notBefore=Nov 26 15:38:35 2026 GMT
notAfter=Nov 26 15:38:34 2031 GMT
serial=4B677B93A25A2DF9
X509v3 Subject Alternative Name:
    DNS:www.se-1-05.lab, DNS:wiki.se-1-05.lab

subject=CN = Pebble Intermediate CA 1d39db
issuer=CN = Pebble Root CA 11477e
```

Вивід кроку 3.5:

```text
nginx: the configuration file /lab/nginx.conf syntax is ok
nginx: configuration file /lab/nginx.conf test is successful

curl: (60) SSL certificate problem: unable to get local issuer certificate

Certificate chain
 0 s:CN = www.se-1-05.lab
   i:CN = Pebble Intermediate CA 1d39db
   a:PKEY: id-ecPublicKey, 256 (bit); sigalg: RSA-SHA256
   v:NotBefore: Nov 26 15:38:35 2026 GMT; NotAfter: Nov 26 15:38:34 2031 GMT

Verify return code: 21 (unable to verify the first certificate)
```

Вивід кроку 3.6:

```text
nginx: the configuration file /lab/nginx.conf syntax is ok
nginx: configuration file /lab/nginx.conf test is successful

server: se-1-05 (https)
Host: www.se-1-05.lab
SNI: www.se-1-05.lab
protocol: TLSv1.3

Certificate chain
 0 s:CN = www.se-1-05.lab
   i:CN = Pebble Intermediate CA 1d39db
   a:PKEY: id-ecPublicKey, 256 (bit); sigalg: RSA-SHA256
   v:NotBefore: Nov 26 15:38:35 2026 GMT; NotAfter: Nov 26 15:38:34 2031 GMT
 1 s:CN = Pebble Intermediate CA 1d39db
   i:CN = Pebble Root CA 11477e
   a:PKEY: rsaEncryption, 2048 (bit); sigalg: RSA-SHA256
   v:NotBefore: Nov 26 15:27:43 2026 GMT; NotAfter: Nov 26 15:27:43 2056 GMT

Verify return code: 0 (ok)

server: se-1-05 (https)
Host: wiki.se-1-05.lab
SNI: wiki.se-1-05.lab
protocol: TLSv1.3
```

| Параметр | Значення |
|---|---|
| Видавець сертифіката сервера | Pebble Intermediate CA 1d39db |
| Видавець сертифіката видавця | Pebble Root CA 11477e |
| Імена в SAN | www.se-1-05.lab, wiki.se-1-05.lab |
| Строк дії (від — до) | 26.11.2026 15:38:35 — 26.11.2031 15:38:34 GMT |
| Тип ключа сервера і алгоритм підпису | id-ecPublicKey, 256 біт; RSA-SHA256 |
| Кількість сертифікатів, які надсилає сервер, у кроці 3.5 і в кроці 3.6 | 1 та 2 відповідно |

### Відповіді на контрольні запитання

1. Хто і як перевірив, що ви контролюєте обидва імена?

Центр сертифікації Pebble перевірив контроль над обома доменними іменами за допомогою HTTP-01. Клієнт lego розмістив файли перевірки на вебсервері, після чого центр сертифікації отримав їх через HTTP. Це підтверджують рядки The server validated our request для обох імен та статуси HTTP 200 у журналі nginx.

2. Чому в кроці 3.5 перевірка не пройшла?

Сервер передавав лише власний сертифікат без проміжного сертифіката видавця. Через це клієнт не зміг побудувати ланцюжок довіри до кореневого центру сертифікації, хоча кореневий сертифікат було вказано правильно. OpenSSL повернув код 21.

3. Що означають id-ecPublicKey і RSA-SHA256?

id-ecPublicKey означає, що сертифікат сервера містить відкритий ключ на основі еліптичних кривих розміром 256 біт. RSA-SHA256 означає алгоритм, за допомогою якого видавець підписав цей сертифікат. Ці значення не суперечать одне одному, оскільки описують різні ключі та операції.

4. Що станеться з перевіркою сервера після перезапуску стенда?

Якщо під час перезапуску Pebble створить новий кореневий центр сертифікації, старий сертифікат не пройде перевірку з новим коренем. Потрібно буде отримати актуальний кореневий сертифікат та перевипустити сертифікат сервера. У реальній інфраструктурі подібна ситуація виникає при заміні кореневого центру сертифікації або зміні довірених коренів. Фактичний перезапуск у цьому завданні не проводився.

### Висновок

Під час виконання завдання я отримав сертифікат для двох доменних імен за протоколом ACME. Перевірив роботу сервера з неповним та повним ланцюжком сертифікатів. Після додавання проміжного сертифіката перевірка завершилася успішно. Обидва доменні імена працюють через HTTPS із використанням TLS 1.3.

## Завдання 4. Діагностика несправностей

Вивід кроку 4.1:

```text
=== f1.se-1-05.lab
curl: (60) SSL certificate problem: self-signed certificate
Certificate chain
 0 s:CN = f1.se-1-05.lab
   i:CN = f1.se-1-05.lab
   v:NotBefore: Nov 26 10:56:03 2026 GMT; NotAfter: Feb 24 10:56:03 2027 GMT
---
Verify return code: 18 (self-signed certificate)
=== f2.se-1-05.lab
curl: (60) SSL certificate problem: certificate has expired
Certificate chain
 0 s:CN = f2.se-1-05.lab
   i:O = OPISM Lab, CN = OPISM Stand Intermediate CA
   v:NotBefore: May 10 10:56:03 2026 GMT; NotAfter: Nov  6 10:56:03 2026 GMT
 1 s:O = OPISM Lab, CN = OPISM Stand Intermediate CA
   i:O = OPISM Lab, CN = OPISM Stand Root CA
   v:NotBefore: Nov 26 10:56:03 2026 GMT; NotAfter: Nov 25 10:56:03 2031 GMT
---
Verify return code: 10 (certificate has expired)
=== f3.se-1-05.lab
curl: (60) SSL: no alternative certificate subject name matches target host name 'f3.se-1-05.lab'
Certificate chain
 0 s:CN = legacy.se-1-05.lab
   i:O = OPISM Lab, CN = OPISM Stand Intermediate CA
   v:NotBefore: Nov 26 10:56:03 2026 GMT; NotAfter: Feb 24 10:56:03 2027 GMT
 1 s:O = OPISM Lab, CN = OPISM Stand Intermediate CA
   i:O = OPISM Lab, CN = OPISM Stand Root CA
   v:NotBefore: Nov 26 10:56:03 2026 GMT; NotAfter: Nov 25 10:56:03 2031 GMT
---
Verify return code: 0 (ok)
=== f4.se-1-05.lab
curl: (60) SSL certificate problem: unable to get local issuer certificate
Certificate chain
 0 s:CN = f4.se-1-05.lab
   i:O = OPISM Lab, CN = OPISM Stand Intermediate CA
   v:NotBefore: Nov 26 10:56:03 2026 GMT; NotAfter: Feb 24 10:56:03 2027 GMT
---
Verify return code: 21 (unable to verify the first certificate)
=== f5.se-1-05.lab
server: web, f5
Certificate chain
 0 s:CN = f5.se-1-05.lab
   i:O = OPISM Lab, CN = OPISM Stand Intermediate CA
   v:NotBefore: Nov 26 10:56:03 2026 GMT; NotAfter: Feb 24 10:56:03 2027 GMT
 1 s:O = OPISM Lab, CN = OPISM Stand Intermediate CA
   i:O = OPISM Lab, CN = OPISM Stand Root CA
   v:NotBefore: Nov 26 10:56:03 2026 GMT; NotAfter: Nov 25 10:56:03 2031 GMT
---
Verify return code: 0 (ok)

```

| Сервер | Помилка `curl` | `Verify return code` | Яка перевірка не пройшла | Рядок виводу, що це доводить | Що має змінити власник сервера |
|---|---|---|---|---|---|
| f1 | self-signed certificate | 18 | Довіра | self-signed certificate | Отримати сертифікат від довіреного CA |
| f2 | certificate has expired | 10 | Строк дії | certificate has expired | Поновити сертифікат |
| f3 | hostname mismatch | 0 | Доменне ім’я | no alternative certificate subject name matches | Виправити ім’я в SAN |
| f4 | unable to get local issuer certificate | 21 | Ланцюжок довіри | unable to verify the first certificate | Додати проміжний сертифікат |
| f5 | Помилки немає | 0 | Усі пройдено | Verify return code: 0 (ok) | Зміни не потрібні |

1. Для сервера з помилкою `unable to get local issuer certificate` визначте, яка це несправність: сервер не надсилає проміжний сертифікат чи сертифікат виданий центром, якому клієнт не довіряє. Чим ці дві несправності відрізняються у виводі `openssl s_client`?

Відповідь: На сервері f4 відсутній проміжний сертифікат. OpenSSL показує лише один сертифікат і повертає код 21. У випадку недовіреного центру сертифікації ланцюжок може бути повним, але його корінь не є довіреним.

2. Якщо серед ваших серверів є сервер з невідповідним ім'ям, чому `openssl s_client` повертає для нього `Verify return code: 0 (ok)`, а `curl` повідомляє про помилку? Якщо такого сервера немає, дайте відповідь для загального випадку.

Відповідь: На сервері f3 сертифікат виданий для іншого доменного імені. OpenSSL без параметра -verify_hostname перевіряє ланцюжок довіри, але не відповідність імені. Curl перевіряє також доменне ім’я, тому повертає помилку.

3. Які з п'яти серверів відповіли б на запит `curl -k`? Що при цьому втрачається порівняно з `--cacert`?

Відповідь: Усі п’ять серверів f1, f2, f3, f4 та f5 успішно відповіли на запит curl -k. Цей параметр вимикає перевірку сертифіката та доменного імені. З’єднання залишається зашифрованим, але справжність сервера не підтверджується.

## Завдання 5. Ціна нового з'єднання

**Прогноз** (записати до вимірювання). Скільки RTT мине до завершення кожного етапу:

| Етап | TLS 1.3, нове з'єднання | TLS 1.2, нове з'єднання | Повторне використання з'єднання |
|---|---|---|---|
| `time_connect` | 1 RTT | 1 RTT | 0 RTT |
| `time_appconnect` | 2 RTT | 3 RTT | 0 RTT |
| `time_starttransfer` | 3 RTT | 4 RTT | 1 RTT |

Вивід кроків 5.2 і 5.3:

```text
=== TLS 1.3 ===
0.080974 0.121157 0.164929 0.205254 0.205338 2 1
0.040414 0.080550 0.124010 0.164349 0.164406 2 1
0.040451 0.080574 0.124490 0.164853 0.164921 2 1
=== TLS 1.2 ===
0.040526 0.080661 0.164763 0.205133 0.205199 2 1
0.040471 0.080621 0.164372 0.204713 0.204768 2 1
0.040445 0.080587 0.164503 0.204872 0.204943 2 1
=== Повторне використання з’єднання ===
0.040515 0.080671 0.125162 0.165563 0.165616 2 1
0.000025 0.000000 0.000000 0.040280 0.040363 2 0
0.000018 0.000000 0.000000 0.040314 0.040386 2 0
```

<!-- Значення в мілісекундах. Для нових з'єднань — медіана трьох вимірювань. -->

| Запит | `namelookup` | `connect` | `appconnect` | `starttransfer` | `total` | `num_connects` |
|---|---|---|---|---|---|---|
| TLS 1.3, нове | 40.451 | 80.574 | 124.490 | 164.853 | 164.921 | 1 |
| TLS 1.2, нове | 40.471 | 80.621 | 164.503 | 204.872 | 204.943 | 1 |
| 5.3, перший запит | 40.515 | 80.671 | 125.162 | 165.563 | 165.616 | 1 |
| 5.3, другий запит | 0.025 | 0 | 0 | 40.280 | 40.363 | 0 |
| 5.3, третій запит | 0.018 | 0 | 0 | 40.314 | 40.386 | 0 |

RTT = 80.574 - 40.451 = 40.123 мс, приблизно 40 мс.

1. Виразіть кожне виміряне значення через RTT. Де вимірювання відрізняється від цілого числа RTT і чим це пояснюється?

Відповідь: Для TLS 1.3 значення namelookup становить приблизно 1 RTT, connect — 2 RTT, appconnect — 3.1 RTT, starttransfer і total — 4.1 RTT. Для TLS 1.2 відповідно 1, 2, 4.1, 5.1 та 5.1 RTT. Для першого запиту кроку 5.3 отримано приблизно 1, 2, 3.1, 4.1 та 4.1 RTT. Для другого і третього запитів DNS, TCP і TLS займають приблизно 0 RTT, а starttransfer і total — 1 RTT. Відхилення пояснюються часом обробки даних, криптографічними операціями та мережевими затримками.

2. Чому `time_namelookup` не близький до нуля, хоча резолвер уже має ім'я в кеші? За яких умов він був би приблизно вдвічі більшим?

Відповідь: Навіть якщо DNS-запис є в кеші резолвера, клієнт повинен надіслати запит та отримати відповідь. Це займає приблизно 1 RTT. За відсутності запису в кеші та необхідності одного додаткового мережевого обміну час може збільшитися приблизно до 2 RTT.

3. Сервіс виконує 200 послідовних запитів до цього сервера. Розрахуйте, скільки часу займе лише очікування мережі, якщо кожен запит встановлює нове з'єднання TLS 1.3, нове з'єднання TLS 1.2 і якщо всі запити йдуть через одне з'єднання.

Відповідь: Без урахування DNS для 200 нових з’єднань TLS 1.3 потрібно 200 * 3 * 40 = 24000 мс (24 с). Для TLS 1.2 потрібно 200 * 4 * 40 = 32000 мс (32 с). При використанні одного з’єднання TLS 1.3 потрібно (3 + 199) * 40 = 8080 мс (8.08 с). Якщо кожне нове з’єднання також потребує DNS-запиту тривалістю 1 RTT, результати становитимуть 32 с, 40 с та 8.12 с відповідно.

## Висновки

**Що виявилося несподіваним.** Результат, який не збігся з очікуванням, і рядок виводу, де це видно:

Під час виконання лабораторної роботи несподіваним виявилося те, що сервер f3 повернув Verify return code: 0 (ok), хоча curl повідомив про невідповідність доменного імені. Це пояснюється тим, що OpenSSL без параметра -verify_hostname не перевіряє відповідність імені сервера. Також встановлено, що повторне використання TLS-з’єднання скорочує загальний час запиту приблизно зі 165 до 40 мс.

**Яке питання залишилося без відповіді.** Що саме не вдалося пояснити; до якого рядка виводу це стосується; що вже перевірено і що з'ясувати не вдалося:

Не вдалося точно встановити причину збільшення часу DNS-пошуку під час першого вимірювання TLS 1.3 до 80.974 мс, тоді як наступні вимірювання становили приблизно 40 мс. Можливо, це пов’язано з додатковим DNS-запитом або відсутністю запису в кеші. Для точного визначення причини необхідно додатково дослідити DNS-трафік.

## Декларація використання ШІ

Використовувалися інструменти ШІ: так.

<!-- Якщо так, заповнити таблицю: один рядок на кожне звернення, що вплинуло на звіт. Промпт наводити дослівно. -->

| № | Інструмент | Промпт (дослівно) | Що використано у звіті і що змінено самостійно |
|---|---|---|---|
| 1 | ChatGPT | Надіслано скріншот результатів виконання команд | Отримано допомогу з аналізом результатів, підготовкою команд та оформленням звіту. Команди виконував самостійно в GitHub Codespaces. |
