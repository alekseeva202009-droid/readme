## Portainer

- > ## Для выполнения этого задания используйте WSL или любой другой Linux или Mac!

**Portainer** — это открытый инструмент с графическим интерфейсом, который упрощает управление контейнерной инфраструктурой (контейнерами, образами, сетями, томами) на базе Docker, Docker Swarm и Kubernetes.

Выполните все этапы работы с проектом по примеру с [Nginx](/Docker/Nginx/READMEe.md)

- > Никогда в разработке не используйте русские имена файлов и каталогов!
- > Никогда в разработке не используйте пробелы и спец.символы в именах файлов и каталогов!
- > Перед созданием проекта убедитесь, что порт, который собираетесь использовать не занят другим приложением!
- > Создание проекта лучше начать с "чистого листа", предварительно остановив и удалив все другие контейнеры и образы!

### 1. Подготовка

> **Создание проекта лучше начать с "чистого листа", предварительно остановив и удалив все другие контейнеры и образы!**

Перед выполнением этого задания рекомендуется завершить и удалить все имеющиеся учебные контейнеры:

Остановить все запущенные контейнеры:
```shell
docker stop $(docker ps -q)
```
Удалить все остановленные или не запущенные (Exited, Created) учебные контейнеры:
```shell
docker container prune
```
![photo](/Docker/Portainer/Screenshot%202026-12-08%20125938.png)

> **Prune** — удаляйте ненужные контейнеры, чтобы не засорять ваш Docker!

Или так удалить все учебные контейнеры (включая запущенные — принудительно):
```shell
docker rm -f $(docker ps -aq)
```
Очистить все ненужные (учебные) тома:
```shell
docker volume prune -a
```
Опционально: можно удалить образы и кеш сборок в Docker

Удаление всех образов
```shell
docker image prune -a
```
Очистить кэш всех сборок:
```shell
docker builder prune -a
```


***

### 2. Вариант с томами (с сохранением данных)

**Git-Bash/Linux/WSL 2.0/Mac**:
```shell
docker run -d \
  --name portainer \
  -p 9000:9000 \
  -p 9443:9443 \
  -v /var/run/docker.sock:/var/run/docker.sock \
  -v portainer_data:/data \
  --restart unless-stopped \
  portainer/portainer-ce:latest
```
![photo](/Docker/Portainer/Screenshot%202026-12-08%20130133.png)

[Подключиться через браузер по http://localhost:9000/](http://localhost:9000/)

![photo](/Docker/Portainer/Screenshot%202026-12-08%20130231.png)

Создайте пароль администратора (>= 8 символов) и войдите в админ-панель и в ней нажать кнопку **Home** чтобы сделать скриншот панели.

Чтобы получить **токен** для создания пользвателя, смотрите лог этого контейнера:
```shell
docker logs portainer
```
![photo](/Docker/Portainer/Screenshot%202026-12-08%20130353.png)

Альтернатива: без токена
```shell
docker run -d \
  --name portainer \
  -p 9000:9000 \
  -p 9443:9443 \
  -v /var/run/docker.sock:/var/run/docker.sock \
  -v portainer_data:/data \
  --restart unless-stopped \
  portainer/portainer-ce:latest \
  --no-setup-token
```
Если не появляется окно создания пароля, то выполните сл.действия:
- `docker run --rm -v portainer_data:/data portainer/helper-reset-password`
- Скопируйте логин и пароль после строки "Use the following password to login:"

![photo](/Docker/Portainer/Screenshot%202026-12-08%20130616.png)

![photo](/Docker/Portainer/Screenshot%202026-12-08%20130746.png)