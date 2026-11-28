# ocapp

Приложение для работника центра занятости. Использует Flask.


## Как работает

- Добавьте вакансии работодателей
- Создайте резюме соискателю
- Одним нажатием кнопки подберите к этому резюме вакансии

## Руководство пользователя

https://oddromancc.github.io/ocapp-docs/

## Инструкция по установке

Введите по одной данные команды в командной строке.

Клонируйте репозиторий:
```
git clone https://github.com/oddromancc/ocapp.git
```
Перейдите в папку ocapp:
```
cd ocapp
```
Создайте виртуальное пространство:
```
python -m venv .venv
```
Активируйте его:
```
.\.venv\Scripts\activate
```
Установка нужных модулей:
```
pip install -r requirements.txt
```
Создайте проект npm:
```
npm init -y
```
Установите TailwindCSS и DaisyUI:
```
npm install tailwindcss@latest @tailwindcss/cli@latest daisyui@latest
```
Создайте .css:
```
npm run build:css
```
Запустите:
```
flask --app .\ocapp.py run
```
