### команды для GIT

1. Инициализируем папку
```bash
git init
```
2. Добавляем файлы 
```bash
git add . #все файлы
git add name_file #конкретный файл
```
3. Добавляем описанние коммита
```bash
git commit -m "text"
```
4. Переименовываем ветку в main
```bash
git branch -M main
```
5. Добавляем репозиторий 
```bash
git remote add origin https://github.com/nataliagoncharenko/git_commands.git (пример)
```
6. Пушим 
```bash
git push -u origin main 
```
---
`origin` - это псевдоним для ссылки на репозиторий, чтобы не указывать ссылку, он был указан в пункте 5. 
