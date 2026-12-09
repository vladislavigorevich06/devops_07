# Л07: Docker basics

## Цель
Изучить основы работы с Docker: запуск готовых контейнеров, создание собственного `Dockerfile`, сборка образа и проброс портов.

## Файлы проекта
* `Dockerfile` — инструкция для сборки кастомного образа на базе Nginx.
* `index.html` — статическая страница, которая копируется внутрь контейнера.
* `README.md` — данный файл.

## Ход выполнения


### 1. Запуск тестового контейнера
Выполнена команда `sudo docker run hello-world` для проверки работоспособности Docker Engine.
<img width="974" height="473" alt="image" src="https://github.com/user-attachments/assets/3d4af076-87b7-4358-a4ff-9e015852500f" />



### 2. Сборка и запуск кастомного образа
Создан `Dockerfile`, который берет за основу легковесный образ `nginx:alpine` и копирует туда локальный `index.html`.
Выполнена сборка образа:

sudo docker build -t my-web-app .
Запущен контейнер с пробросом порта (хост 8080 -> контейнер 80):
<img width="974" height="695" alt="image" src="https://github.com/user-attachments/assets/1d1303ec-fa32-4f00-9cc9-8b0732462123" />



bash
sudo docker run -d -p 8080:80 --name my-web-container my-web-app
3. Проверка работы
Выполнен запрос curl http://localhost:8080. Контейнер успешно отдает кастомную страницу.
Список запущенных контейнеров (docker ps) подтверждает, что контейнер my-web-container работает.
<img width="974" height="278" alt="image" src="https://github.com/user-attachments/assets/faa0e4d1-f713-4190-88db-c7c0f0aa7c8b" />


Итог
Отработаны базовые команды Docker: run, build, ps. Изучен принцип написания Dockerfile и маппинга портов.
