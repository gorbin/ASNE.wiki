1. Создайте standalone приложение [https://vk.com/editapp?act=create](https://vk.com/editapp?act=create)
3. Сохраните ID Вашего приложения
4. Заполните поля «Название пакета для Android»,«Main Activity для Android», «Отпечаток сертификата для Android»
5. Отпечаток сертификата вы можете получить с помощью keytool

    ```
    keytool -exportcert -alias androiddebugkey -keystore path-to-debug-or-production-keystore -list -v 
    ```

    Удалив все двоеточия, Вы получите отпечаток своего ключа. 
    или с помощью VK SDK
    Если Вы уже добавили SDK в свой проект, можно использовать следующую функцию в любой Activity Вашего приложения.

    ```java
    String[] fingerprints = VKUtil.getCertificateFingerprint(this, this.getPackageName()); 
    ```
4. Используйте **ID Вашего приложения** как VK ключ в ASNE

Подробнее: [https://vk.com/dev/android_sdk](https://vk.com/dev/android_sdk)