4. 📦 Способ 2: Установка PyCharm через сторонний APT-репозиторий (только amd64)
   ⚠️ Важно: Этот репозиторий поддерживает только архитектуру amd64 (обычные компьютеры). На arm64 (Raspberry Pi) используйте Snap.

4.1 Проверка архитектуры
dpkg --print-architecture
✅ Ожидаемый вывод для amd64: amd64

Если вывод другой (например, arm64), используйте Snap.

4.2 Установка вспомогательных пакетов
sudo apt install ca-certificates curl gpg -y
Что делает: Устанавливает пакеты для работы с HTTPS и GPG-ключами.

4.3 Импорт GPG-ключа репозитория
curl -fsSL https://s3.eu-central-1.amazonaws.com/jetbrains-ppa/0xA6E8698A.pub.asc | sudo gpg --dearmor --yes -o /usr/share/keyrings/jetbrains-ppa-archive-keyring.gpg
Что делает: Скачивает и преобразует GPG-ключ репозитория в бинарный формат.

4.4 Добавление репозитория (DEB822)
sudo tee /etc/apt/sources.list.d/jetbrains-ppa.sources > /dev/null <<EOF
Types: deb
URIs: http://jetbrains-ppa.s3-website.eu-central-1.amazonaws.com
Suites: any
Components: main
Architectures: amd64
Signed-By: /usr/share/keyrings/jetbrains-ppa-archive-keyring.gpg
EOF
Что делает: Создаёт файл репозитория. Обратите внимание, что URL использует HTTP (AWS S3 не поддерживает HTTPS для статического хостинга), но пакеты подписаны GPG.

4.5 Установка PyCharm
sudo apt update
sudo apt install pycharm -y
4.6 Проверка установки
command -v pycharm
ls -ld /opt/pycharm
✅ Ожидаемый вывод: /usr/bin/pycharm и директория /opt/pycharm.

5. 🖥️ Запуск PyCharm
   5.1 Запуск из терминала
   Для Snap (после перезагрузки):

pycharm
или

snap run pycharm
Для APT:

pycharm
5.2 Запуск из меню приложений
Нажмите Super (клавиша с логотипом Windows), введите PyCharm, нажмите на иконку.

6. 🔄 Обновление PyCharm
   Обновление Snap-версии
   sudo snap refresh pycharm
   Обновление APT-версии
   sudo apt update
   sudo apt install --only-upgrade pycharm -y
7. ⚠️ Решение типичных проблем
   7.1 Ошибка: snap: command not found
   Симптом: snap не найден.

Причина: Snapd не установлен.

Решение: Установите Snapd (раздел 3.1) и перелогиньтесь.

7.2 Ошибка: конфликт Signed-By при добавлении APT-репозитория
Симптом: sudo apt update выдаёт ошибку:

Conflicting values set for option Signed-By
Причина: Вы добавили репозиторий дважды (например, старый jetbrains-ppa.list).

Решение: Удалите старый файл:

sudo rm -f /etc/apt/sources.list.d/jetbrains-ppa.list
sudo apt update
7.3 PyCharm не запускается после установки Snap
Симптом: snap run pycharm не работает.

Причина: Snap-пути не добавлены в PATH.

Решение: Выйдите из системы и зайдите снова (или перезагрузитесь).

7.4 Ошибка: APT-репозиторий не работает на arm64
Симптом: При попытке добавить репозиторий на arm64 возникают ошибки.

Причина: Репозиторий поддерживает только amd64.

Решение: Используйте Snap на arm64.

8. 🗑️ Удаление PyCharm
   Удаление Snap-версии
   sudo snap remove pycharm
   Удаление APT-версии
   sudo apt remove --purge pycharm -y
   sudo apt autoremove -y
   Удаление репозитория (опционально):

sudo rm -f /etc/apt/sources.list.d/jetbrains-ppa.sources
sudo rm -f /usr/share/keyrings/jetbrains-ppa-archive-keyring.gpg
sudo apt update
Удаление пользовательских настроек (опционально)
⚠️ Осторожно: Удаляет все настройки, плагины и кэш PyCharm.

Для APT-версии:

rm -rf ~/.config/JetBrains/PyCharm*
rm -rf ~/.cache/JetBrains/PyCharm*
rm -rf ~/.local/share/JetBrains/PyCharm*
Для Snap-версии:

rm -rf ~/snap/pycharm
9. 📝 Чек-лист: всё готово к работе
   [ ] Система обновлена (sudo apt update && sudo apt upgrade -y)
   [ ] Выбран и выполнен один из способов установки (Snap / APT)
   [ ] PyCharm запускается из меню приложений или терминала
   [ ] (Для Snap) snap list pycharm показывает установленный пакет
   [ ] (Для APT) command -v pycharm показывает /usr/bin/pycharm
   [ ] (Для APT) архитектура amd64 (проверено через dpkg --print-architecture)
10. 🏁 Заключение
	Вы установили PyCharm на Debian. Если вы выбрали Snap — получили официальный пакет от JetBrains с автоматическими обновлениями. Если выбрали APT — получили интеграцию с системным менеджером пакетов, но репозиторий неофициальный и работает только на amd64. PyCharm — это мощная IDE для разработки на Python, которая поддерживает виртуальные окружения, отладку, тестирование и интеграцию с Git.

Что дальше?

Создайте новый проект Python и настройте виртуальное окружение
Установите плагины (например, для работы с Docker, Markdown, Database Tools)
Настройте интерпретатор Python в PyCharm (Settings → Project → Python Interpreter)
Изучите сочетания клавиш (Ctrl+Shift+A — поиск действий)
Установите Git и настройте интеграцию в PyCharm
Опубликовано в Debian
Отмечено Debian