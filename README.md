<!DOCTYPE html>
<html>
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <style>
        body { background: #000; color: #fff; font-family: sans-serif; margin: 0; padding: 0; }
        .header { background: #000; padding: 30px 15px; text-align: center; }
        .avatar { 
            width: 80px; 
            height: 80px; 
            border-radius: 50%; 
            border: 2px solid #a020f0; 
            display: inline-block;
            box-shadow: 0 0 15px rgba(160, 32, 240, 0.5);
            /* Аватарка суретін осы жерге қоюға болады */
        }
        .name { font-size: 24px; font-weight: bold; margin: 15px 0 10px 0; color: #fff; }
        
        /* СТАТУС ФОРУМ ИЕСІ (Жылтырайтын) */
        .badge { 
            background: linear-gradient(90deg, #8a2be2, #c71585, #8a2be2);
            background-size: 200% auto;
            color: white; 
            padding: 6px 20px; 
            border-radius: 6px; 
            font-size: 13px; 
            font-weight: bold;
            display: inline-block; 
            box-shadow: 0 0 15px rgba(138, 43, 226, 0.8);
            border: 1px solid #fff;
            animation: shine 2s linear infinite;
        }

        @keyframes shine { to { background-position: 200% center; } }

        /* БӨЛІМДЕР */
        .container { padding: 15px; }
        .box { background: #1a1a1a; padding: 15px; border-radius: 5px; margin-bottom: 12px; border-left: 4px solid #a020f0; }
        .title { color: #a020f0; font-weight: bold; font-size: 16px; margin-bottom: 5px; }
        .desc { color: #888; font-size: 12px; }

        /* Бөлгіш сызық */
        .divider { border-bottom: 2px solid #a020f0; margin: 0 15px; }

        footer { text-align: center; color: #444; font-size: 10px; margin-top: 30px; padding: 20px; }
    </style>
</head>
<body>

<div class="header">
    <div class="avatar"></div> <div class="name">DevAisultan</div>
    <div class="badge">👑 ФОРУМ ИЕСІ</div>
</div>

<div class="divider"></div>

<div class="container">
    <div class="box">
        <div class="title">Новости проекта</div>
        <div class="desc">Темы: 12 • Сообщения: 840</div>
    </div>

    <div class="box">
        <div class="title">Государственные организации</div>
        <div class="desc">Темы: 64 • Сообщения: 1,5K</div>
    </div>

    <div class="box">
        <div class="title">Криминальные организации</div>
        <div class="desc">Темы: 42 • Сообщения: 920</div>
    </div>
</div>

<footer>
    BLESS ROLEPLAY © 2026
</footer>

</body>
</html>
