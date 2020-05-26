# Welcome to the ReArtsy wiki!
ReArtsy - это проект по моделированию в Revit живописных и графических художественных произведений (картин) с использованием данных из базы сайта [www.artsy.net](https://www.artsy.net/). В проекте разработан комплекс элементов моделирующих картины и набор скриптов для автоматического получения данных из базы сайта и приведение модели в соответствие этим данными.
Разработка может быть полезна для проектирования художественных галерей, оформления интерьеров. Для планирования и эксплуатации художественных выставок.

## Цель разработки
Скрипт разработан для автоматизации моделирования художественных произведений (картин) и получения данных по ним из внешних баз данных через WEB API; для демонстрации возможностей работы Dynamo Revit c WEB API, на примере сайта [www.artsy.net](https://www.artsy.net/).

### 1. [Определения](https://github.com/IharValasatau/ReArtsy/wiki/2.-%D0%A1%D0%B8%D1%81%D1%82%D0%B5%D0%BC%D0%BD%D1%8B%D0%B5-%D1%82%D1%80%D0%B5%D0%B1%D0%BE%D0%B2%D0%B0%D0%BD%D0%B8%D1%8F)
### 2. [Системные требования](https://github.com/IharValasatau/ReArtsy/wiki/2.-%D0%A1%D0%B8%D1%81%D1%82%D0%B5%D0%BC%D0%BD%D1%8B%D0%B5-%D1%82%D1%80%D0%B5%D0%B1%D0%BE%D0%B2%D0%B0%D0%BD%D0%B8%D1%8F)
### 3. [Принцип работы и перечень скриптов](https://github.com/IharValasatau/ReArtsy/wiki/3.-%D0%9F%D1%80%D0%B8%D0%BD%D1%86%D0%B8%D0%BF-%D1%80%D0%B0%D0%B1%D0%BE%D1%82%D1%8B-%D0%B8-%D0%BF%D0%B5%D1%80%D0%B5%D1%87%D0%B5%D0%BD%D1%8C-%D1%81%D0%BA%D1%80%D0%B8%D0%BF%D1%82%D0%BE%D0%B2)
### 3.[0 ReArtsy Добавить общие параметры.dyn](https://github.com/IharValasatau/ReArtsy/wiki/3.0-ReArtsy-%D0%94%D0%BE%D0%B1%D0%B0%D0%B2%D0%B8%D1%82%D1%8C-%D0%BE%D0%B1%D1%89%D0%B8%D0%B5-%D0%BF%D0%B0%D1%80%D0%B0%D0%BC%D0%B5%D1%82%D1%80%D1%8B.dyn)
### 3.[1 ReArtsy Получить данные с Artsy.net.dyn](https://github.com/IharValasatau/ReArtsy/wiki/3.1-ReArtsy-%D0%9F%D0%BE%D0%BB%D1%83%D1%87%D0%B8%D1%82%D1%8C-%D0%B4%D0%B0%D0%BD%D0%BD%D1%8B%D0%B5-%D1%81-Artsy.net.dyn) 
### 3.[2 ReArtsy Обновить Модель.dyn](https://github.com/IharValasatau/ReArtsy/wiki/3.2-ReArtsy-%D0%9E%D0%B1%D0%BD%D0%BE%D0%B2%D0%B8%D1%82%D1%8C-%D0%9C%D0%BE%D0%B4%D0%B5%D0%BB%D1%8C.dyn)
### 4. [Исходные данные](https://github.com/IharValasatau/ReArtsy/wiki/4.-%D0%98%D1%81%D1%85%D0%BE%D0%B4%D0%BD%D1%8B%D0%B5-%D0%B4%D0%B0%D0%BD%D0%BD%D1%8B%D0%B5)
### 5. [Проверенный список Художников](https://github.com/IharValasatau/ReArtsy/wiki/5.-%D0%9F%D1%80%D0%BE%D0%B2%D0%B5%D1%80%D0%B5%D0%BD%D0%BD%D1%8B%D0%B9-%D1%81%D0%BF%D0%B8%D1%81%D0%BE%D0%BA-%D1%81%D1%81%D1%8B%D0%BB%D0%BE%D0%BA-%D0%BD%D0%B0-%D0%A5%D1%83%D0%B4%D0%BE%D0%B6%D0%BD%D0%B8%D0%BA%D0%BE%D0%B2)
### 6. [Требования к модели Revit](https://github.com/IharValasatau/ReArtsy/wiki/6.-%D0%A2%D1%80%D0%B5%D0%B1%D0%BE%D0%B2%D0%B0%D0%BD%D0%B8%D1%8F-%D0%BA-%D0%BC%D0%BE%D0%B4%D0%B5%D0%BB%D0%B8-Revit-(RVT))
### 7. [Известные проблемы ReArtsy](https://github.com/IharValasatau/ReArtsy/wiki/7.-%D0%98%D0%B7%D0%B2%D0%B5%D1%81%D1%82%D0%BD%D1%8B%D0%B5-%D0%BF%D1%80%D0%BE%D0%B1%D0%BB%D0%B5%D0%BC%D1%8B-ReArtsy)

![ReArtsy - Вид модели](https://lh3.googleusercontent.com/SBtoEGIhej9Rin5NrBkyoOSyC17Ooa2rWnRzjqgWpiLOyuxmuyktf51B1BrLx60McUgPncf_sqIoZSlwM0AXpJzAx3v1d8R_LM-1z3b_ToDQsX5_gxy9WBsTxc8IdgLd6_V5vT1vcvMYtT9MYXXXrzMZpe1DpnF69nh8AXY_DolXogFS8yrPw_iYUpFD860jaTC6wxj8UtBRq6rf0N1jj8HWlJ-MtdBWGit5F1Y1prmBUp0KPR988WtRnxcnuGkLH4BaVVS14_s3L4aduUmhnzA1doOyzSLYb_5Uw3YgsFt7eDv1A0S-DF1EhVKsgDr7yUE4AXPiroRElaEZCSH_qDHnTsjOqZyOTZjqEethCE2xEh5hMfJplPJG30u6dU403FKJMXEAmXg8tRz5DTKbLxuYn0CjQR1ROKZbgGCp8TghCqIDXzt-T47q9_kDSm1HLV7ZYch0DqNVUAMETcbg70RubptPoK2iAme0c03SIn_qyBh680cwt2__ZQ_NFz2IawnoeVnjc4RGUcrWUCz9iwHKgzbR8Kug1DJSoBkmc5whQlc3ma06C4jFzcsiSxRv-W72PmOkMCWahG2pf7ep8MoiTwJMwmgC_H24bwTyZ1G8fRgwjhGRNqLldrQLYZ4T1ftWJSAT_n1NXfPjkRo3_2OSNThfCKah3zJKjlxyrOoIvpQqmJuYxwRLfaxceQ=w1172-h580-no?authuser=0)

![ReArtsy - Вид модели 2](https://lh3.googleusercontent.com/WB5dnSw6nwaHXbrPQvOlGazM61JIGdI1EUenXOWHt8ZHU36-cd_I6B7jmzhX2vbXtBGEDEhlth96nUrwe6CmapfUMESjoaEo5FdEBBqUlBpv_l92XwjxfEuu8t38O_4SBjb9UolLKsDqm3YVb1Q3oHxFswpws4c9bC0-W3-aKOkzI30nZv1TR9PmYROzOHx3h51hfzf8GrnRu6NyviVZHgzEauYiWOKKc363DvqjmmUQLW5L6d7PXrqzvPHwvovTyvy7Yn4yBM2Ea-n_wx5n-iLpNjMjII53rGJ4O4VYVZt5tAlr5rix0BP59C55Y9oq_fVlms_h-mkeAplf-8Myy3ZR7wTSYbcMWlUO-BlJuandp6wBhcvT1d3Spl5u6gW0Y2U1c1-SLvMhkDhm1QagdXf5OQJIunlrXiK8u4IDVrRTpDFbKd7a7E4Itdr6aQ3-oAVLVQ3vL9w_SnUVaUI2rSvekn1yWY6c0jioUsl5wLjZ15Gnabxn-B9E1kxqaZigcCVb-w-InOjHdeiXl-S8e9tRA6F2AXaKkDLg43Cc1Xn1Zjb_QUKtHcBq1SYPZYaHPpAo_NMq6QYoTaHJRbSXrU2j7A44Vye39n5oFLY6Ql50UhwIA6RX_4M4SQn-Tid4foDIxjqGJyo2AJ6Nkhbz3AabHkvhKFGDxhbbcjPvZ73yYuQW9rswwFTkwmKcCQ=w1591-h865-no?authuser=0)


