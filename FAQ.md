* **Книги**
   * Книга по MVC5 ( http://metanit.com/sharp/mvc5/ )

* **Если говорит что файл *.woff2 не найден.**

Необходимо найти файл: 

`C:\Users\[user]\Documents\IISExpress\config\applicationhost.config`

Найти в нем строку:

`<mimeMap fileExtension=".woff" mimeType="font/x-woff" />`

и заменить на

`<mimeMap fileExtension=".woff" mimeType="application/font-woff" />`

`<mimeMap fileExtension=".woff2" mimeType="application/font-woff" />`