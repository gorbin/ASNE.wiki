1. Open [https://developers.facebook.com/](https://developers.facebook.com/)
2. Register as developer
3. Add new app
![Create new app](http://i.imgur.com/VTpmspj.png)
4. Open **Dashboard**, where you can find **App ID**
![Dashboard](http://i.imgur.com/gyLjQc4.png)
5. Add **App ID** in your AndroidManifest.xml 
    ```xml
    <application>

            <meta-data
                android:name="com.facebook.sdk.ApplicationId"
                android:value="**App ID**"
            />

    </application>
    ```
6. Open **Settings** and Add your email
![Add your email](http://imgur.com/9UN7XBl.png)
7. Add platform **+ Add Platform** and choose **Android**
![Add platform](http://imgur.com/WyuFe9m.png)
8. Add your **package name** from your AndroidManifest.xml 
9. For hash key use 'keytool':
    ```
    keytool -exportcert -alias <RELEASE_KEY_ALIAS> -keystore <RELEASE_KEY_PATH> | openssl sha1 -binary | openssl base64
    ```

    Or programmatically:

    ```java
    public void printHashKey() {
       try {
          PackageInfo info = getActivity().getPackageManager().getPackageInfo("com.gorbin.androidsocialnetworksextended.asne",
          PackageManager.GET_SIGNATURES);
          for (Signature signature : info.signatures) {
             MessageDigest md = MessageDigest.getInstance("SHA");
             md.update(signature.toByteArray());
             Log.d("HASH KEY:", Base64.encodeToString(md.digest(), Base64.DEFAULT));
          }
       } catch (PackageManager.NameNotFoundException e) {
       } catch (NoSuchAlgorithmException e) {
       }
       }
    ```
![Android settings](http://imgur.com/CEWBcwf.png)
11. Open **Status & Review** and start app
![Start](http://imgur.com/iJtE5dm.png)
More detailed: [https://developers.facebook.com/docs/android/getting-started/](https://developers.facebook.com/docs/android/getting-started/)