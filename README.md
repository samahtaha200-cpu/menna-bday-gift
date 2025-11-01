# menna-bday-gift
Best friend 
<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>عيد ميلاد أغلى صديقة</title>
    
    <style>
        /* ------------------------------------- */
        /* 1. تنسيقات CSS (الشكل الجمالي)       */
        /* ------------------------------------- */
        body {
            background-color: #e3f2fd; /* لون خلفية أزرق فاتح وناعم */
            font-family: 'Arial', Tahoma, sans-serif;
            text-align: center;
            padding: 20px;
            display: flex;
            justify-content: center;
            align-items: center;
            min-height: 100vh;
            margin: 0;
        }
        #container {
            background-color: #ffffff;
            padding: 40px;
            border-radius: 25px;
            border: 5px solid #42a5f5; /* إطار أزرق سماوي */
            box-shadow: 0 10px 20px rgba(0, 0, 0, 0.2);
            max-width: 90%;
            width: 550px;
            animation: fadeIn 1.2s ease-out; 
        }
        h1 {
            color: #1565c0; /* لون أزرق غامق */
            font-size: 2.5em;
            margin-bottom: 5px;
        }
        h2 {
            color: #d81b60; /* لون أحمر توتي لتسليط الضوء على الاسم */
            font-size: 1.8em;
            margin-bottom: 30px;
            font-weight: normal;
        }
        .intro-text {
            color: #546e7a;
            font-size: 1.1em;
            margin-bottom: 35px;
        }
        #revealButton {
            background-color: #ffca28; /* لون أصفر ذهبي */
            color: #333;
            border: none;
            padding: 18px 35px;
            margin-top: 15px;
            cursor: pointer;
            border-radius: 30px;
            font-size: 1.3em;
            font-weight: bold;
            letter-spacing: 1px;
            transition: background-color 0.3s, transform 0.1s;
        }
        #revealButton:hover {
            background-color: #ffb300;
            transform: scale(1.02);
        }
        #message {
            color: #388e3c; 
            font-size: 1.4em;
            margin-top: 50px;
            line-height: 2;
            padding: 25px;
            background-color: #e8f5e9; /* خلفية خضراء فاتحة للرسالة */
            border-radius: 15px;
            display: none; 
            font-weight: bold;
        }
        
        @keyframes fadeIn {
            from { opacity: 0; transform: translateY(-30px); }
            to { opacity: 1; transform: translateY(0); }
        }
    </style>
</head>
<body>

    <div id="container">
        <h1>⭐ عيد ميلاد أحلى بيست فريند ⭐</h1>
        
        <h2>إلى: منة</h2> 
        
        <p class="intro-text">
            كل يوم معك هو هدية، واليوم هو يوم هديتك! اضغطي لتبدأ الاحتفالات...
        </p>
        
        <button id="revealButton">اكشفي عن رسالتك الخاصة 💌</button>
        
        <p id="message">
            **منة يا أغلى صديقة،**
            <br>
            كل سنة وأنتِ منورة حياتي، شكرًا لوجودك وسندك ودعمك المستمر. أتمنى لكِ عامًا مليئًا بالضحك والسعادة وتحقيق كل ما تتمنيه وأكثر.
            <br>
            **أحبك يا صديقتي!**
        </p>

    </div>

    <script>
        /* ------------------------------------- */
        /* 3. كود JavaScript (التفاعل)          */
        /* ------------------------------------- */
        document.getElementById('revealButton').onclick = function() {
            // إظهار الرسالة
            document.getElementById('message').style.display = 'block';
            
            // إخفاء الزر
            this.style.display = 'none';
        };
    </script>
</body>
</html>
