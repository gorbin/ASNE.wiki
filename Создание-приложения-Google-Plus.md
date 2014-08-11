1. Откройте [https://console.developers.google.com/project](https://console.developers.google.com/project)
2. Создайте новый проект
3. Откройте **APIs** слева
4. Найдите и включите **Google+ API**
5. Откройте **Credentials**
6. Добавьте **Create New Client ID**
7. Выбирите **INSTALLED APPLICATION** -> **Android**
8. Введите ваш **package name**
9. Для получения SHA1 ключа воспользуйтесь `keytool`
```
keytool -exportcert -alias androiddebugkey -keystore path-to-debug-or-production-keystore -list -v
```

Подробнее: [https://developers.google.com/console/help/new/#installedapplications](https://developers.google.com/console/help/new/#installedapplications)