# Домашнее задание к занятию «Оркестрация группой Docker-контейнеров на примере Docker Compose»

Выполнил: Samigullin Dinar Nailevich (langix)

---

## Задача 1. Сборка и публикация образа в Docker Hub

Образ `custom-nginx:1.0.0` собран из кастомного Dockerfile (nginx + стартовая страница
«I will be DevOps Engineer!») и загружен в Docker Hub под тегом `1.0.0`.

Репозиторий на Docker Hub: https://hub.docker.com/r/langix/custom-nginx/general

![Сборка и push образа](docker/task1/img/01_build_push.png)
![Образ в Docker Hub](docker/task1/img/01_dockerhub.png)

---

## Задача 2. Запуск контейнера и переименование

Контейнер запущен из образа `custom-nginx:1.0.0` в фоне с именем
`Samigullin_Dinar_Nailevich-custom-nginx-t2` и публикацией порта `127.0.0.1:8080`,
после чего переименован командой `docker rename` в `custom-nginx-t2`.

![Запуск и переименование контейнера](docker/task2/img/02_run_rename_chain.png)

---

## Задача 3. docker attach, SIGINT и правка конфигурации

**Подключение и завершение.** После `docker attach` нажатие `Ctrl-C` отправляет
сигнал SIGINT главному процессу nginx — в логе видно
`signal 2 (SIGINT) received, exiting`, процесс завершается с кодом `Exited (0)`.
Контейнер живёт, пока жив его главный процесс: когда nginx получает SIGINT и
заканчивает работу, контейнер останавливается вместе с ним. Перезапуск — `docker restart`.

**Правка конфигурации.** Вход внутрь контейнера с оболочкой bash, установка `nano`,
замена `listen 80` на `listen 81`, `nginx -s reload`, проверка `curl` внутри контейнера.

**Почему пропал доступ по 8080.** Флаг `-p 127.0.0.1:8080:80` при запуске связал порт
хоста 8080 с портом контейнера **80**. Публикация порта создаётся в момент запуска
контейнера и не следует за изменениями конфигурации nginx: после замены на
`listen 81` nginx принимает соединения на 81, а проброс по-прежнему ведёт на 80,
где никто не слушает. Порт публикации нельзя изменить у работающего контейнера —
нужно пересоздать его с новым маппингом: `docker rm -f <имя>` и запуск с
`-p 127.0.0.1:8080:81`. Альтернатива без пересоздания — правка
`/etc/docker/...` через остановку демона, но на практике проще пересоздать контейнер.

![attach, Ctrl-C, чистое завершение по SIGINT](docker/task3/img/03_attach_sigint_clean.png)
![вход в контейнер и правка конфига](docker/task3/img/03_attach_conf_fix.png)
![исправление публикации порта](docker/task3/img/03_port_fix.png)

---

## Задача 4. Работа с volume

Контейнер запущен с подключённым volume, внутри записан файл, после удаления
контейнера данные остались на хосте — volume переживает контейнер.

![Запуск контейнера с volume](docker/task4/img/04_volume_run.png)
![Проверка данных в volume после удаления контейнера](docker/task4/img/04_volume_check.png)

---

## Задача 5. Docker Compose: include, Portainer, свой registry

### Манифест docker-compose.yaml (registry)

Классический манифест со службой registry. Атрибут `version` убран — в актуальных
версиях Docker Compose он устарел (obsolete) и только порождает warning:

```yaml
services:
  registry:
    image: registry:2
    restart: always
    ports:
      - "5000:5000"
```

### Манифест compose.yaml (portainer + include)

Главный манифест подключает второй через include: одна команда поднимает оба файла,
а `docker compose config --services` показывает службы из обоих манифестов.

```yaml
include:
  - docker-compose.yaml

services:
  portainer:
    image: portainer/portainer-ce:latest
    restart: always
    network_mode: host
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock
```

### Запуск и проверка

```bash
docker compose config --services   # portainer и registry — include работает
docker compose up -d               # поднимаются оба сервиса
docker compose ps
```

![Запуск compose с include: services, up -d, ps](docker/task5/img/include.png)

### Portainer

Portainer доступен на `127.0.0.1:9000`. Через веб-интерфейс развёрнут стек
`nginx-stack`: образ из задачи 1, порт 9090, страница «I will be DevOps Engineer!».

![Первый вход в Portainer, создание администратора](docker/task5/img/portainer_admin.png)
![Стек nginx-stack в Portainer](docker/task5/img/portainer_stack.png)

### Push в свой registry и inspect

Образ ретегирован и отправлен в локальный registry (`localhost:5000`),
корректность контейнера проверена через `docker inspect` в интерфейсе Portainer.

![Push образа в свой registry и проверка curl](docker/task5/img/push_registry.png)
![Inspect контейнера в Portainer](docker/task5/img/portainer_inspect.png)

Проверка страницы стека:

![Страница «I will be DevOps Engineer!» на 127.0.0.1:9090](docker/task5/img/curl.png)

### Orphan-сценарий

При удалении службы из манифеста повторный `up -d` предупреждает об orphan-контейнере,
флаг `--remove-orphans` убирает лишний контейнер, `down` корректно гасит стек.

![Orphan warning, --remove-orphans и down](docker/task5/img/orphans.png)

### Ответы на контрольные вопросы

1. **Какой файл Compose возьмёт, если в каталоге лежат и `docker-compose.yaml`, и `compose.yaml`?**
   Приоритет у `compose.yaml` — современное имя. Docker Compose предупреждает
   `Found multiple config files with supported names` и использует `compose.yaml`,
   что видно на скриншоте запуска.
2. **Что делает директива include?**
   Подключает внешний манифест к текущему: службы из подключённого файла становятся
   частью общего проекта — одной командой `up` поднимаются контейнеры из обоих файлов.
3. **Почему warning про атрибут `version`?**
   Спецификация Compose объявляет `version` устаревшим: версия формата теперь
   определяется набором используемых полей, а не явным атрибутом. Он игнорируется,
   и его рекомендуют удалять из манифеста.

---

## Структура репозитория

```
devops-homework/
├── README.md
└── docker/
    ├── task1/img/  01_build_push.png, 01_dockerhub.png
    ├── task2/img/  02_run_rename_chain.png
    ├── task3/img/  03_attach_sigint_clean.png, 03_attach_conf_fix.png, 03_port_fix.png
    ├── task4/img/  04_volume_run.png, 04_volume_check.png
    └── task5/
        ├── compose.yaml
        ├── docker-compose.yaml
        └── img/     include.png, portainer_admin.png, portainer_stack.png,
                     portainer_inspect.png, push_registry.png, curl.png, orphans.png
```
