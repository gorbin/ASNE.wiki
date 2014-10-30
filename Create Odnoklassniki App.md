1. Register as developer [http://ok.ru/devaccess](http://ok.ru/devaccess)
2. [Create new app](http://apiok.ru/wiki/pages/viewpage.action?pageId=42476486)
3. [Add App](http://ok.ru/dk?st.cmd=appsInfoMyDevList)
![App settings](http://imgur.com/lplPJzV.png)
4. Then you will get message to your email cntaining **APP_ID, APP_PUBLIC_KEY, APP_SECRET_KEY**
4a. Fulfill "Список разрешённых redirect_uri" with "okauth://okXXXXXXXXXX"
5. Add to AndroidManifest.xml 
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
    where XXXXXXXXX your app id 

For sharing from your app you need **VALUABLE_ACCESS**:
For getting it from odnoklassniki fust send them email to oauth@odnoklassniki.ru with your app id and shortname