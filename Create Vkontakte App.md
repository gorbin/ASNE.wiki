1. Create standalone app [https://vk.com/editapp?act=create](https://vk.com/editapp?act=create)
![Create app](http://imgur.com/IwHYb34.png)
3. Save your app ID
![appId](http://imgur.com/WSmmU2M.png)
4. Fill fields «Package name for Android»,«Main Activity for Android», «Fingerprint for Android»
![appId](http://imgur.com/ckwlayP.png)
5. Fingerprint you can get using keytool

    ```
    keytool -exportcert -alias androiddebugkey -keystore path-to-debug-or-production-keystore -list -v 
    ```

    Removing all ":", you will get Fingerprint. 
    or using VK SDK(asne-facebook)
    
    ```java
    String[] fingerprints = VKUtil.getCertificateFingerprint(this, this.getPackageName()); 
    ```
4. Use **App ID** as VK Key in ASNE

More detailed: [https://vk.com/dev/android_sdk](https://vk.com/dev/android_sdk)