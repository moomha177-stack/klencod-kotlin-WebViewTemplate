# قالب WebView بسيط بلغة Java

## طريقة الاستخدام

1. افتح المجلد `WebViewTemplate` في Android Studio.
2. افتح الملف:
   `app/src/main/java/com/example/webviewtemplate/MainActivity.java`
3. غيّر هذا السطر إلى رابط موقعك:

```java
private static final String WEBSITE_URL = "https://example.com";
```

مثال:

```java
private static final String WEBSITE_URL = "https://www.example.com";
```

4. اضغط **Sync Project with Gradle Files**.
5. لتجربة التطبيق اضغط **Run**.
6. لإنشاء APK من القائمة:
   **Build > Build Bundle(s) / APK(s) > Build APK(s)**

سيظهر ملف APK عادة داخل:
`app/build/outputs/apk/debug/app-debug.apk`

## ملاحظات

- يجب أن يبدأ الرابط بـ `https://` قدر الإمكان.
- إذا كان موقعك يبدأ بـ `http://` فقط، أخبرني أو أضف إعداد cleartext traffic في ملف Manifest.
- تم تفعيل JavaScript وDOM Storage لأن معظم المواقع الحديثة تحتاجهما.
- زر الرجوع في الهاتف يرجع إلى الصفحة السابقة داخل الموقع.
