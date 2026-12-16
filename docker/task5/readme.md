# Docker: compose, registry, Portainer (Netology, task 5)

## Ответы на контрольные вопросы

**1. Какой файл запустился и почему?**
Docker Compose при наличии нескольких конфигов выбирает по приоритету:
compose.yaml → compose.yml → docker-compose.yaml → docker-compose.yml
(первый найденный). В каталоге лежали compose.yaml и docker-compose.yaml —
запустился compose.yaml, о чём compose прямо сказал: WARN ... Using compose.yaml.

**2. Что такое orphan containers?**
Контейнеры, созданные ранее этим же проектом compose, но больше не описанные
в текущем манифесте. Compose их не удаляет молча, а предупреждает и предлагает
--remove-orphans. В нашем случае после удаления compose.yaml осиротел
task5-portainer-1: он был создан из этого манифеста, а в текущем (registry)
его уже нет.

**3. Почему version: '3' выдаёт warning?**
В Compose V2 спецификация объединена: поле version объявлено устаревшим и
игнорируется. Достаточно убрать его из манифеста.

## Ход работы

1. Запуск portainer и registry (компоуз с include).
2. Push custom-nginx в локальный registry + проверка (_catalog, tags).
3. Portainer: создание админа (с setup token после истёкшего таймаута),
   окружение local.
4. Стек nginx-stack из образа 127.0.0.1:5000/custom-nginx, порт 9090:80.
5. Проверка curl http://127.0.0.1:9090.
6. Inspect контейнера в Portainer (Config от AppArmorProfile до Driver).
7. Очистка: rm compose.yaml → warning про orphan → --remove-orphans → down.

## Скриншоты
| № | Что на скриншоте | Файл |
|---|---|---|
| 1 | Запущен portainer + registry | 01_run.png |
| 2 | После include: оба сервиса подняты | 02_include.png |
| 3 | tag + push + _catalog + tags | 03_push.png |
| 4 | Создание админа / дашборд | 04_admin.png |
| 5 | Стек nginx-stack Running | 05_stack.png |
| 6 | curl ответ nginx | 06_curl.png |
| 7 | Inspect контейнера (Config) | 07_inspect.png |
| 8 | Orphan warning + remove-orphans | 08_orphan.png |
| 9 | docker compose down, проект погашен | 09_down.png |


## Результаты выполнения Task 5

Ниже представлены скриншоты работы стека:

![Интерфейс Portainer UI](img/01_portainer_ui.png)
*Рис. 1: Интерфейс Portainer (стек nginx-stack поднят, контейнер в статусе Running).*

![Запуск стека через docker compose up](img/02_compose_up.png)
*Рис. 2: Вывод команды docker compose up (видны предупреждения об устаревшем поле version, они не критичны).*

![Список запущенных контейнеров](img/03_compose_ps.png)
*Рис. 3: Статус контейнеров (docker ps) — все сервисы запущены.*

![Логи контейнеров](img/04_compose_logs.png)
*Рис. 4: Логи сервисов (docker logs) — видны ошибки подключения к Registry, требующие донастройки.*
