<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
    <meta charset="UTF-8">
    <style>
        body { background-color: black; color: #00FF00; font-family: 'Courier New', Courier, monospace; overflow: hidden; padding: 20px; }
        #terminal { font-size: 20px; line-height: 1.5; }
    </style>
</head>
<body>

    <div id="terminal"></div>

    <script>
        const terminal = document.getElementById('terminal');
        const lines = [
            "جاري الاتصال بالسيرفر...",
            "تم اختراق جدار الحماية (Firewall)...",
            "الوصول إلى الملفات الشخصية...",
            "تحذير: تم الكشف عن بيانات حساسة!",
            "جاري تحميل الصور والملفات...",
            "تمت السيطرة على الكاميرا والميكروفون.",
            "ERROR: SYSTEM FAILURE",
            "لا تحاول إغلاق المتصفح، فقد فات الأوان.",
            "مرحبا بك في نظامنا الجديد."
        ];

        let i = 0;
        function typeLine() {
            if (i < lines.length) {
                terminal.innerHTML += lines[i] + "<br>";
                i++;
                setTimeout(typeLine, 1200); // سرعة ظهور الجمل
            } else {
                document.body.style.backgroundColor = "red";
                document.body.style.color = "white";
                terminal.innerHTML += "<h1>تم اختراق الجهاز بنجاح!</h1>";
            }
        }

        setTimeout(typeLine, 1000);
    </script>
</body>
</html>
