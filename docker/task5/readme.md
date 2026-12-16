# Docker Lab: Task 5

## Выполненные пункты

1. **Запуск Portainer и Registry**
   Оба контейнера запущены через compose.

   ![Запуск сервисов](img/01_run.png)

2. **Конфигурация и первый запуск**
   Созданы docker-compose.yaml и compose.yaml, выполнен первый up -d.

   ![Конфигурация](img/02_config.png)

3. **Tag, Push и проверка репозитория**
   Образ затегован, загружен в локальный registry, проверен каталог (тот же кадр, что и пункт 1).

   ![Tag and Push](img/01_run.png)

4. **Создание администратора**
   Вход под пользователем admin в Portainer.

   ![Admin](img/04_admin.png)

5. **Стек nginx-stack Running**
   Стек запущен в Portainer, образ взят из локального registry (тот же кадр, что и пункт 4).

   ![Stack](img/04_admin.png)

6. **Проверка ответа Nginx**
   curl к порту 9090 возвращает страницу (нижняя часть кадра из пункта 1).

   ![Curl](img/01_run.png)

7. **Inspect контейнера (Config)**
   Извлечены ключевые параметры конфигурации контейнера Portainer: Image, Cmd, Entrypoint, Volumes.

   ![Inspect](img/07_inspect.png)

8. **Обработка orphan-контейнеров**
   Сироты удалены через --remove-orphans.

   ![Orphans](img/08_orphans.png)

9. **Остановка стека**
   Выполнен docker compose down, все ресурсы удалены (нижняя часть кадра из пункта 8).

   ![Down](img/08_orphans.png)
