<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>اختيار الموضوع</title>
  <style>
    body {
      font-family: "Cairo", sans-serif;
      background: linear-gradient(135deg, #2193b0, #6dd5ed);
      color: #222;
      margin: 0;
      padding: 0;
      display: flex;
      flex-direction: column;
      align-items: center;
    }
    h1 {
      margin-top: 30px;
      color: #fff;
      text-shadow: 1px 1px 4px #000;
    }
    .container {
      background: #fff;
      padding: 20px;
      border-radius: 15px;
      margin: 20px;
      width: 90%;
      max-width: 700px;
      box-shadow: 0 4px 15px rgba(0,0,0,0.2);
    }
    input, button {
      width: 100%;
      padding: 10px;
      margin: 8px 0;
      border-radius: 8px;
      border: 1px solid #ccc;
    }
    button {
      background: #2193b0;
      color: white;
      cursor: pointer;
      transition: background 0.3s;
    }
    button:hover {
      background: #17657a;
    }
    .topic-card {
      background: #f5f5f5;
      padding: 10px;
      margin: 5px;
      border-radius: 8px;
      cursor: pointer;
      transition: 0.2s;
      border: 2px solid transparent;
    }
    .topic-card:hover { background: #e0f7fa; transform: scale(1.02); }
    .selected { border-color: #2193b0; background: #b2ebf2; }
  </style>
</head>
<body>

  <h1>📘 اختيار الموضوع</h1>

  <div class="container">
    <form id="topicForm" action="https://formspree.io/f/mvgwdaea" method="POST">
      <label>الاسم واللقب:</label>
      <input type="text" name="name" required placeholder="اكتب اسمك الكامل" />

      <label>الموضوع المختار:</label>
      <input type="text" name="topic" id="selectedTopic" readonly placeholder="اختر موضوعًا من القائمة أدناه" />

      <div id="topicList"></div>

      <button type="submit">📨 إرسال</button>
    </form>
  </div>

  <script>
    const topics = [
      "الذات والوعي",
      "رحلتك الخاصة: كيف تكتشف نفسك قبل أن تختار طريقك؟",
      "من الفوضى إلى التركيز: فن إدارة انتباهك في زمن التشويش",
      "الذكاء العاطفي… كيف تفهم قلبك قبل أن تحاول فهم الآخرين؟",
      "القيم الشخصية: البوصلة الخفية التي تقود قراراتك",
      "بين الشغف والواقعية: كيف تختار مسارك دون أن تندم؟",
      "فن الهدوء الذكي: كيف تكون ثابتًا في عالم متسارع؟",
      "لغة الجسد الخفية: كيف “تتحدث” دون أن تنطق؟",
      "التأثير بدون سلطة: كيف تقود الآخرين بأسلوبك فقط؟",
      "كيف تبدأ محادثة تغيّر حياتك؟",
      "الكاريزما… مهارة أم طبيعة؟ كيف تبني حضورك بثقة؟",
      "الذكاء الاجتماعي في العلاقات الجامعية والمهنية",
      "فن الإقناع: كيف تزرع فكرة في ذهن شخص آخر؟",
      "كيف تولد الأفكار العظيمة؟ (تقنيات التفكير الإبداعي)",
      "من فكرة إلى تأثير: كيف تحوّل حلمك إلى مشروع يخدم الآخرين؟",
      "الريادة الهادفة: أن تربح وتُحدث فرقًا في الوقت نفسه",
      "التجارة الإلكترونية والذكاء الاصطناعي: فرص جيل جديد",
      "العمل الحر: الحرية كخيار مهني حقيقي",
      "الذكاء الاصطناعي والإنسان: من يخدم من؟",
      "كيف تتعامل مع الفشل دون أن تفقد شغفك؟"
    ];

    const list = document.getElementById('topicList');
    const selectedInput = document.getElementById('selectedTopic');

    topics.forEach(topic => {
      const div = document.createElement('div');
      div.textContent = topic;
      div.className = 'topic-card';
      div.onclick = () => {
        document.querySelectorAll('.topic-card').forEach(c => c.classList.remove('selected'));
        div.classList.add('selected');
        selectedInput.value = topic;
      };
      list.appendChild(div);
    });
  </script>

</body>
</html>
