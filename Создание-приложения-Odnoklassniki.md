1. Зарегистрируйтесь как разработчик [http://ok.ru/devaccess](http://ok.ru/devaccess)
2. [http://apiok.ru/wiki/pages/viewpage.action?pageId=42476486](Создать приложение)
3. Затем вы получите письмо с **APP_ID, APP_PUBLIC_KEY, APP_SECRET_KEY**
4. Добавьте в ваш AndroidManifest.xml 
    ```xml
    <activity
        android:name="ru.ok.android.sdk.OkAuthActivity"
        android:launchMode="singleTask"
        android:configChanges="orientation">
        <intent-filter>
            <action android:name="android.intent.action.VIEW" />
     
            <category android:name="android.intent.category.DEFAULT" />
            <category android:name="android.intent.category.BROWSABLE" />
 
            <data
                android:scheme="okauth"
                android:host="okXXXXXXXXX" />
        </intent-filter>
    </activity>
    ```
    где XXXXXXXXX id вашего приложения

для отправки сообщений и более полной работы вашего приложения с ОК, вам потребуется получить **VALUABLE_ACCESS**:
Данное право выставляется со стороны Одноклассников. Для запроса следует отправить email с идентификатором и shortname приложения на адрес oauth@odnoklassniki.ru
