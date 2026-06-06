=== Структура проекта

app/ - корневая папка
    database_install/ - папка с sql скриптами и инструкцией
        - create_db.sql
        - insert_data.sql
        - how2install.txt
    resources/ - папка с картинками, логотипами, xlsx файлами
        - перечислять не буду, там много
    windows/ - папка (python package) с фреймами приложения
        - __init__.py
        - auth_window.py
        - main_window.py
        - order_edit_window.py 
        - order_list_window.py
        - product_edit_window.py
    config.py - найстройки приложения
    database.py - функционал работы с БД 
    main.py - точка входа
    README.txt - текущий файл
    run.bat - файл для запуска приложения
files/ - папка с диаграммами, docx файлами
    - ERD.docx - erd диграмма
    - block.pdf - блок-схема приложения
    - Описание.docx - файл со скриншотами приложения


=== Быстрый старт

1. Создать и заполнить базу данных, как это описано в database_install/how2install.txt
2. Убедиться, что в config.py указаны верные данные для входа
3. Запустить двойным кликом по run.bat или находясь в папке app запустить в терминале "python main.py" 


=== Данные для входа 

Логины и пароли взяты из user_import.xlsx, три вида роли:
 - Админ: 94d5ous@gmail.com / uzWC67
 - Менеджер: ptec8ym@yahoo.com / LdNyos
 - Авторизованный клиент: yzls62@outlook.com / JlFRCZ     -   функционал, согласно заданию, ничем не отличается от роли "Гость" 



=== Ссылка на github:
 - https://github.com/Savilie/Kresichenko-DemEkzamen