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

## [Скриншоты](https://photos.app.goo.gl/zkgmM6VCdnfs4ATLA)
