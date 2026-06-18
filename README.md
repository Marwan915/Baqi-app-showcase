<div align="center">
  <img src="./BaqiLogo.png" alt="Baqi Logo" width="150" />

  # تطبيق باقي | Baqi App 🌿
  
  **🔗 رابط التطبيق | App Link:**  
  [https://baqi-frontend.pages.dev/](https://baqi-frontend.pages.dev/)

  <br/>
  <img src="./QR CODE Baqi app.png" alt="QR Code" width="120" />
</div>

<br/>

---

### 🇸🇦 نبذة عن التطبيق (عربي)

تطبيق **باقي** فكرته بسيطة: كم مرة ترمي أكل، أدوية، أو حتى منتجات تجميل لأن صلاحيتها انتهت وأنت ناسيها؟ التطبيق هذا يحل المشكلة.
تدخل التطبيق، تصور تاريخ الانتهاء المكتوب على العلبة، والتطبيق يتعرف عليه من الصورة ويحفظه لك. وقبل ما ينتهي المنتج، بيجيك إشعار يذكرك تستخدمه.

**ليش سويته؟**
- عشان نقلل الهدر (الفلوس والنعمة اللي تروح بالزبالة).
- التطبيق ما يطلب منك تسجل دخول أبداً، وما يرفع صورك لأي سيرفر (قراءة التواريخ تصير جوا جهازك بس)، فخصوصيتك مضمونة 100%.
- يمديك تضيفه في شاشة جوالك الرئيسية كأنه تطبيق عادي (PWA).

**التقنيات المستخدمة بشكل عام:**
الواجهة مبنية بـ React، والباك-إند على Cloudflare Workers مع قواعد بيانات D1. والتعرف على التواريخ يتم محلياً باستخدام تقنية (OCR).

---

### 🇺🇸 About the App (English)

**Baqi** is a simple app that helps you track expiration dates for your food, cosmetics, and medicine so you don't end up throwing them away. 

You just open the app, scan the printed expiry date with your camera, and it saves it for you. Before the product expires, you get a push notification reminding you to use it.

**Why I built it:**
- To stop wasting money and resources.
- The app requires zero login. It doesn't upload your photos anywhere (the camera processing happens entirely on your local device). Your privacy is 100% guaranteed.
- It works as a Progressive Web App (PWA) so you can install it right to your home screen.

**Tech Stack:**
Built with React, Cloudflare Workers, D1 Database, and local on-device OCR AI.

---

### 📱 Screenshots | صور من التطبيق

<div align="center">
  <table>
    <tr>
      <td align="center">
        <b>الرئيسية | Home</b><br/>
        <img src="./main page.png" width="250" />
      </td>
      <td align="center">
        <b>المسح بالكاميرا | Camera Scan</b><br/>
        <img src="./add prodcut camera.jpeg" width="250" />
      </td>
      <td align="center">
        <b>إضافة يدوية | Manual Add</b><br/>
        <img src="./add product manully.png" width="250" />
      </td>
    </tr>
  </table>
</div>
