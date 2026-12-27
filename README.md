# ЛР 3. Сервис заявок ИТ-отдела

Команды для Windows PowerShell выполняются из каталога it-service-desk. Нужны Python 3.12 и запущенный MySQL Community Server 8.4 на 127.0.0.1:3306. Для демонстрации серверной части Angular и Node.js не требуются.

## Первый запуск

Распакуйте архив в отдельный каталог. Локальные пароли, .venv и node_modules в архив не входят.

```powershell
python -m venv backend/.venv
.\backend\.venv\Scripts\Activate.ps1
python -m pip install -r backend/requirements-dev.txt
python database/bootstrap.py
Copy-Item backend/.env.example backend/.env
notepad backend/.env
```

Сначала bootstrap запрашивает пароль администратора MySQL, затем новый пароль service_desk_app (от 12 символов). В backend/.env укажите второй пароль в DB_PASSWORD. Для паролей с пробелами или # используйте одинарные кавычки. Сохраните файл. Не публикуйте его. При повторном запуске пропустите инициализацию и активируйте окружение.

Если service_desk или service_desk_app уже существуют, используйте существующую конфигурацию ЛР 3 либо выберите новые имена командой `python database/bootstrap.py --database service_desk_course --app-user course_app` и поменяйте DB_NAME и DB_USER в .env. Не загружайте seed повторно.

## Демонстрация

Оставьте порт 5000 свободным. На учебной базе с исходными данными выполните

```powershell
python tools/demo_lr3.py
```

Сценарий сам запускает и останавливает Flask дважды. Он сверяет GROUP BY и статистику, проверяет ошибку при equipmentId=999, создаёт заявку, сравнивает её до и после перезапуска, меняет статус, читает события и удаляет только созданную заявку. При повторе ID увеличится. Пример вывода находится в results/demo.txt.

Для ручной проверки выполните в первом терминале
```powershell
cd backend
python -m flask --app app run --port 5000
```
Во втором терминале из корня проекта
```powershell
.\backend\.venv\Scripts\Activate.ps1
python tools/request.py GET /api/health
python tools/request.py GET /api/tickets
python tools/request.py GET /api/stats
python tools/request.py POST /api/tickets --data requests/create-ticket.json
```
Перезапустите Flask через Ctrl+C и повторный запуск. Используйте ID из Location в команде `python tools/request.py GET /api/tickets/4`. SQL для сверки находится в database/check_lr3.sql.

## Тесты

В MySQL под администратором один раз создайте отдельную пустую базу. Замените текст в кавычках своим тестовым паролем.
```sql
CREATE DATABASE service_desk_course_test CHARACTER SET utf8mb4;
CREATE USER 'course_test'@'localhost' IDENTIFIED BY 'ВставьтеСвойПароль123!';
GRANT ALL PRIVILEGES ON service_desk_course_test.* TO 'course_test'@'localhost';
```

Тесты удаляют и создают таблицы заново. Используйте только выделенную тестовую базу с суффиксом _test. В PowerShell из корня с активированным окружением
```powershell
$env:TEST_DB_NAME='service_desk_course_test'
$env:TEST_DB_HOST='127.0.0.1'
$env:TEST_DB_PORT='3306'
$env:TEST_DB_USER='course_test'
$env:TEST_DB_PASSWORD=(Get-Credential -UserName course_test -Message 'Пароль тестовой БД').GetNetworkCredential().Password
python tools/require_test_db.py
cd backend
python -m pytest -q
```

Ожидается 46 passed без skipped. Для отладки из backend в этом же терминале запустите
```powershell
python -m pdb -m pytest -qs tests/test_api_mysql.py::test_transaction_rollback_when_event_fails
```
Вводите команды из ../results/pdb-commands.txt по очереди. Строка 34 соответствует commit, строка 36 — rollback. После завершения введите q. Журналы находятся в results.
