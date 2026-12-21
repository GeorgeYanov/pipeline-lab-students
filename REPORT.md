# Сквозной пайплайн — GeorgeYanov

[Репозиторий](https://github.com/GeorgeYanov/pipeline-lab-students) · [Результаты GitHub Actions](https://github.com/GeorgeYanov/pipeline-lab-students/actions) · [Снимки и доказательства](#приложение)

## Занятие 1

- [Исходный коммит](https://github.com/GeorgeYanov/pipeline-lab-students/tree/8adaaf6) и [первый прогон CI](https://github.com/GeorgeYanov/pipeline-lab-students/actions/runs/50796250708). Локально на Python 3.12 Ruff и все три теста прошли.
- Trivy нашёл 9 `CRITICAL` в исходном образе `python:3.8-slim` и остановил джобу `docker`. Перешёл на `python:3.12-slim`, после чего проверка `CRITICAL` прошла. [Красный прогон](https://github.com/GeorgeYanov/pipeline-lab-students/actions/runs/50796379230/job/156759339785) · [зелёный прогон](https://github.com/GeorgeYanov/pipeline-lab-students/actions/runs/50796517564).
- Проверенный образ опубликован в `ghcr.io/georgeyanov/pipeline-lab`. [Публикация](https://github.com/GeorgeYanov/pipeline-lab-students/actions/runs/50796661705/job/156760302480) · [теги GHCR](https://github.com/users/GeorgeYanov/packages/container/package/pipeline-lab).
- Из `localhost:18081/docker/georgeyanov/pipeline-lab` скачал SHA-тег и запустил контейнер через Compose на порту `18080`. `docker compose ps` показал `Up`, `/health` вернул `{"status":"ok"}`, а `/` — `{"service":"demo-app","version":"0d16ae7128d61b1b829e80429418a0430e46f697"}`.

Локальный прогон даёт обратную связь до пуша. CI проверяет те же условия для каждой опубликованной ревизии в чистом окружении.

Фрагменты журналов первого CI и контрольного сканирования:

```text
Ruff: All checks passed!
pytest: 3 passed in 0.13s
Trivy, python:3.8-slim: Total: 9 (CRITICAL: 9)
Trivy, python:3.12-slim: Debian 13.8, 0 CRITICAL
```

## Занятие 2

### 1. Кэш pip и Docker

В [workflow](.github/workflows/ci.yml) `setup-python` использует `cache: pip` с ключом по `app/requirements-dev.txt`. Buildx импортирует `type=gha` и экспортирует `type=gha,mode=max`.

```yaml
# actions/setup-python@v5 → with
cache: pip
cache-dependency-path: app/requirements-dev.txt

# docker/build-push-action@v6 → with
cache-from: type=gha
cache-to: type=gha,mode=max
```

| Прогон | Джоба `docker` |
| --- | ---: |
| [Первый прогон с новым кэшем](https://github.com/GeorgeYanov/pipeline-lab-students/actions/runs/50796661705/job/156760302480) | 54 с |
| [Повтор без изменения исходников приложения](https://github.com/GeorgeYanov/pipeline-lab-students/actions/runs/50797048635/job/156761626393) | 43 с |

Во втором логе есть `importing cache manifest from gha` и шаги `CACHED`. Buildx повторно использовал слои, включая установку зависимостей. Публикация через `docker push` отправляет тот же локальный образ, который проверил Trivy, без второй сборки.

```text
#7 importing cache manifest from gha:10137799498253500516
#8 CACHED
#9 CACHED
#10 CACHED
#11 CACHED
```

### 2. Версия из git-тега

`docker/metadata-action` добавляет полный `sha-<хэш>`, семвер для `v*` и `latest` для `main`. Для стабильного релиза `latest` добавляется автоматически правилом semver. На `main` `APP_VERSION` получает хэш, на теге `v0.1.0` получает `0.1.0`. [Правила тегирования](.github/workflows/ci.yml) · [пакет в GHCR](https://github.com/users/GeorgeYanov/packages/container/package/pipeline-lab).

```yaml
uses: docker/metadata-action@v5
with:
  images: ${{ env.IMAGE }}
  tags: |
    type=sha,format=long
    type=semver,pattern={{version}}
    type=raw,value=latest,enable=${{ github.ref == 'refs/heads/main' }}
```

Ответ `curl.exe http://localhost:18080/` после запуска образа `0.1.0` из кэша JCR совпал с [логом smoke](https://github.com/GeorgeYanov/pipeline-lab-students/actions/runs/50798662905/job/156767555669):

```json
{"service":"demo-app","version":"0.1.0"}
```

### 3. HIGH и `.trivyignore`

Без фильтра Trivy насчитал 51 `HIGH` в пакетах Debian. У находок не было доступных исправленных версий в используемом выпуске, поэтому обновление пакетов в этом образе сразу их не устраняет. [Исходный отчёт Trivy](https://github.com/GeorgeYanov/pipeline-lab-students/actions/runs/50797125813/job/156761891883).

С `ignore-unfixed: true` не осталось `HIGH` или `CRITICAL` с доступным исправлением. В [`.trivyignore`](.trivyignore) записана причина отсутствия исключений и условие повторной проверки. [Прогон с фильтром](https://github.com/GeorgeYanov/pipeline-lab-students/actions/runs/50797405821/job/156762817335).

### 4. Сломанный workflow

| Ошибка | Исправление |
| --- | --- |
| [Лишний отступ перед Ruff](https://github.com/GeorgeYanov/pipeline-lab-students/actions/runs/50797684242) | Выровнял `run` с соседними шагами. |
| [Заглавные буквы в имени образа](https://github.com/GeorgeYanov/pipeline-lab-students/actions/runs/50797785783/job/156764066522) | Привёл имя и пространство имён GHCR к нижнему регистру. |
| [Публикация без авторизации](https://github.com/GeorgeYanov/pipeline-lab-students/actions/runs/50797866955/job/156764376692) | Добавил `docker/login-action` перед публикацией. |

[Исправленный прогон](https://github.com/GeorgeYanov/pipeline-lab-students/actions/runs/50798035243) прошёл. Временный workflow удалён в [`4f0ea8b`](https://github.com/GeorgeYanov/pipeline-lab-students/commit/4f0ea8b).

### 5. Smoke-тест

Джоба `smoke` скачивает по digest опубликованный образ из конкретного прогона, запускает контейнер и с повторами проверяет HTTP-ответ `/health`. `jq` сравнивает поле `version` из `/` со значением, переданным сборке.

```yaml
smoke:
  needs: docker
  runs-on: ubuntu-latest
  permissions:
    packages: read
  env:
    IMAGE_REF: ${{ needs.docker.outputs.image-ref }}
    EXPECTED_VERSION: ${{ needs.docker.outputs.version }}
```

- [Ожидаемо красный smoke с HTTP 500](https://github.com/GeorgeYanov/pipeline-lab-students/actions/runs/50798200201/job/156766373767). Оставил пример в ветке `codex/smoke-failure`, чтобы он публиковал только собственный SHA-тег.
- [Зелёный прогон main](https://github.com/GeorgeYanov/pipeline-lab-students/actions/runs/50802723779/job/156781425169). Рабочий `/health` возвращает `{"status":"ok"}`.

### 6. Promotion

В JCR создал remote `docker-ghcr` (`https://ghcr.io`), virtual `docker` с включённым `docker-ghcr` и локальные Docker-репозитории `docker-staging-local`, `docker-release-local`. Для доступа к публичному GHCR включил `Enable Token Authentication` в remote. [Настройка прокси GHCR](https://jfrog.com/help/r/artifactory-what-it-looks-like-a-ghcr-io-repository-in-artifactory).

Порт реестра и Custom Base URL этого стенда — `localhost:18081`, UI — `localhost:18082`. Для его повторного запуска используется [локальный Compose override](deploy/jcr.local.yml), данные остаются в томах проекта `pipeline-lab`.

```powershell
docker compose -p pipeline-lab -f docker-compose.yml -f deploy/jcr.local.yml up -d
```

```powershell
$env:ARTIFACTORY_REGISTRY = 'localhost:18081'
$version = '1.0.0'
$source = "$env:ARTIFACTORY_REGISTRY/docker/georgeyanov/pipeline-lab:$version"
$staging = "$env:ARTIFACTORY_REGISTRY/docker-staging-local/pipeline-lab:$version"

docker login $env:ARTIFACTORY_REGISTRY
docker pull $source
docker tag $source $staging
docker push $staging
jf rt docker-promote pipeline-lab docker-staging-local docker-release-local --source-tag=$version --copy=true
jf rt s "docker-release-local/pipeline-lab/$version/*"
```

В release копируется тот же образ, который прошёл проверку в staging. `--source-tag` ограничивает операцию выбранной версией, `--copy` сохраняет образ в staging. [Справочник JFrog CLI](https://docs.jfrog.com/artifactory/docs/docker-advanced-operations).

Фактический вывод promotion обеих версий:

```text
[Info] Promoted image pipeline-lab to: docker-release-local repository.
{"status_code": 200, "message": "OK"}

docker-release-local/pipeline-lab/1.0.0/manifest.json
docker-release-local/pipeline-lab/1.0.1/manifest.json
```

У каждой версии digest образа совпал в кэше и в release. Манифест `1.0.0` также проверил через API хранилища JCR: SHA-1 в обоих репозиториях `e059dd3b1207d0078b64c60ba7d13c65a78a11bb`.

### 7. Откат

После promotion обеих версий `APP_VERSION` выбирает готовый образ в [release-репозитории](deploy/docker-compose.yml). Для проверки версии `1.0.1` ожидается дополнительное поле `message`.

```powershell
$env:APP_VERSION = '1.0.1'
docker compose -f deploy/docker-compose.yml pull
docker compose -f deploy/docker-compose.yml up -d
curl.exe -fsS http://localhost:8080/

$env:APP_VERSION = '1.0.0'
docker compose -f deploy/docker-compose.yml pull
docker compose -f deploy/docker-compose.yml up -d
curl.exe -fsS http://localhost:8080/
```

```text
До отката  {"message":"Pipeline lab","service":"demo-app","version":"1.0.1"}
После      {"service":"demo-app","version":"1.0.0"}
/health    {"status":"ok"}
```

Откат от начала `pull` до успешных запросов занял **6,54 с**. Локальное переключение на `1.0.1` заняло 6,18 с, а её CI от старта первой джобы до окончания smoke — 85 с. Сборка на сервере добавила бы установку зависимостей и риск получить другой образ из того же исходного кода. `latest` меняется при публикации, а тег конкретной версии позволяет выбрать известный релиз.

Контрольный повтор занял **6,66 с**. `docker compose ps` показал работающий контейнер на `1.0.0` из release. [Запись команд и ответов при повторе](report-evidence/rollback.txt).

### 8. Полный цикл

| Ревизия | Проверка |
| --- | --- |
| `main` | [Lint, тесты, сборка, Trivy, GHCR и smoke прошли](https://github.com/GeorgeYanov/pipeline-lab-students/actions/runs/50802723779). |
| `v1.0.0` | [Smoke вернул `{"service":"demo-app","version":"1.0.0"}`](https://github.com/GeorgeYanov/pipeline-lab-students/actions/runs/50799089830/job/156769026130). |
| `v1.0.1` | [Smoke вернул `{"message":"Pipeline lab","service":"demo-app","version":"1.0.1"}`](https://github.com/GeorgeYanov/pipeline-lab-students/actions/runs/50799493329/job/156770354366). |

После проверки полного цикла `docker compose ps` показал `Up` для `demo-app` с образом `localhost:18081/docker-release-local/pipeline-lab:1.0.0` на порту `8080`. В [деплое](deploy/docker-compose.yml) задан `docker-release-local`. Временный workflow удалён, [`.trivyignore`](.trivyignore) хранит пояснение, откат проверен за 6,54 с.

## Приложение

| Проверка | Снимки |
| --- | --- |
| Занятие 1. Исходный репозиторий и CI | [Исходный коммит `8adaaf6`](report-evidence/lesson1-initial.jpg) · [Первый прогон](report-evidence/lesson1-lint.jpg) |
| Занятие 1. Trivy | [Исходный образ](report-evidence/lesson1-trivy-red.jpg) · [Поддерживаемый Python](report-evidence/lesson1-trivy-green.jpg) |
| Занятия 1 и 2. Публикация релизных тегов | [Пакет и теги в GHCR](report-evidence/ghcr-package.jpg) |
| Задание 1. Замер кэша | [Холодный прогон, 54 с](report-evidence/task01-cold.jpg) · [Повторный прогон, 43 с](report-evidence/task01-warm.jpg) |
| Задание 4. Исправление шаблона | [Зелёный учебный workflow](report-evidence/task04-fixed.jpg) |
| Задание 5. Smoke | [HTTP 500](report-evidence/task05-red.jpg) · [Зелёный прогон](report-evidence/task05-green.jpg) |
| Задание 8. Файлы и пайплайн | [Единственный workflow](report-evidence/task08-workflows.jpg) · [`.trivyignore`](report-evidence/task08-trivyignore.jpg) · [Compose для release](report-evidence/task08-deploy.jpg) |
| Задание 8. Прогоны | [`main`](report-evidence/task08-main.jpg) · [`v1.0.0`](report-evidence/task08-v100.jpg) · [`v1.0.1`](report-evidence/task08-v101.jpg) |
| Задания 6 и 7. Локальная проверка | [Вывод команд JCR](report-evidence/jcr-promotion.txt) · [Журнал повторного отката](report-evidence/rollback.txt) |
| Задание 8. Приложение после отката | [`/health`](report-evidence/local-health.jpg) · [Версия на `/`](report-evidence/local-version.jpg) |

Перед живым показом запустить проект `pipeline-lab` с Compose override из задания 6. Команды задания 7 переключают приложение на `1.0.1` и возвращают `1.0.0`.
