# Домашнее задание к занятию «Работа сети Интернет (часть 2): HTTP, HTTPS, HTTP2» - Лунев Федор Владимирович

### Задача

Теперь о том, что вам нужно сделать: настройте сервер аналогично задаче, пришлите:
* сертификат
---
```
-----BEGIN CERTIFICATE-----
MIID2DCCAsCgAwIBAgIUch1Wh5K/gjIGKjcpKEFmIOFjv8kwDQYJKoZIhvcNAQEL
BQAwbjELMAkGA1UEBhMCUlUxDzANBgNVBAgMBk1vc2NvdzEPMA0GA1UEBwwGTW9z
Y293MREwDwYDVQQKDAhTZWN1cml0eTERMA8GA1UECwwIU2VjdXJpdHkxFzAVBgNV
BAMMDm5ldG9sb2d5LmxvY2FsMB4XDTI2MDIwNzA5MTczNVoXDTI3MDIwNzA5MTcz
NVowbjELMAkGA1UEBhMCUlUxDzANBgNVBAgMBk1vc2NvdzEPMA0GA1UEBwwGTW9z
Y293MREwDwYDVQQKDAhTZWN1cml0eTERMA8GA1UECwwIU2VjdXJpdHkxFzAVBgNV
BAMMDm5ldG9sb2d5LmxvY2FsMIIBIjANBgkqhkiG9w0BAQEFAAOCAQ8AMIIBCgKC
AQEAsLk/UhjiCSiiiHvZ6OilWl0pbbPb9QwKsiH5/2UcDe1OCDdwkIymOZTDOF9n
hhba0zw//sJcUtIN2BQkdZoqgP8klh11ZUo5WDjkTgo2dr+iH+0tXeNCsUhdArTr
kRQZyKE/ul/GlwC7LVwzzmazesvp10a5wBIxCEvr8gLkIN37GycA4woGdA8VacTi
Yo5d7o8lIkeQi8YoHqyx3cSDrjI5eYT2j4oowBTsSGS+0KnwTInDl28pvL+xtQD1
S4SSM46JtGjDqSeTwoSV6zXN0fHZ0UvfBUz+mEA3y321ziaJyVN73e7l0pOu3w7C
Sjr3/hUme0NT9o5rXQhazsVLOQIDAQABo24wbDAdBgNVHQ4EFgQUJWb6Btm0jyFq
UREJq7M9Wx7aEuMwHwYDVR0jBBgwFoAUJWb6Btm0jyFqUREJq7M9Wx7aEuMwDwYD
VR0TAQH/BAUwAwEB/zAZBgNVHREEEjAQgg5uZXRvbG9neS5sb2NhbDANBgkqhkiG
9w0BAQsFAAOCAQEARxAO8i34bmyuzi9zuY3ZXv9GaT/1W4oIQlpBYw2+2dN3iaiu
PA1xfbinQfz4euuFhmZPaaaWlYOdu+RZAp06o5gSwvjKD/9jWjIcZzwn9HA1Hl0c
e8IC8/GXO+tF8MTrIEf9SPjZ+zV1DZpWo35oSKQk07sloYJNWpd+AvVANkxQD+Ji
2zoSBds+lecc4sNVTWmM34WSPlUwY4pQfEYZVlQ95k19rBoh7s0VHSpb7guL19W2
YVKH4iRr7osLP4IiuWlyDuK2Ofw+yIbp74I3nIHoNzFLbiKKbbbu5XuCd2h6u4Fs
vF1qlMzLreRjS8sr9X/37My6y2O+rrDFOwI2BA==
-----END CERTIFICATE-----
```

**[Скачать сертификат (cert.crt)](file/cert.crt)**

* пришлите скриншоты открытия веб-сервера в Windows (в браузере Chrome), на которых видно:

    * что страница загружается по HTTP2
---
![Проверка протокола HTTP2](img/1.PNG)

    * скриншот серийного номера сертификата при просмотре в браузере
---
![Серийный номер в браузере](img/2.PNG)

---

![Проверка OpenSSL на сервере](img/3.PNG)

---

