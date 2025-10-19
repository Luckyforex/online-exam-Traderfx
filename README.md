<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width,initial-scale=1">
  <title>Online Forex/Stock Exam</title>
  <style>
    body{font-family:system-ui,-apple-system,Segoe UI,Roboto,'Helvetica Neue',Arial;margin:0;padding:16px;background:#f7f7fb;color:#111}
    .card{background:#fff;border-radius:10px;box-shadow:0 6px 18px rgba(20,20,50,.06);padding:18px;margin:12px 0}
    h1{margin:0 0 8px}
    label{display:block;margin:8px 0 4px;font-weight:600}
    input,textarea,select,button{font-size:15px;padding:8px;border-radius:6px;border:1px solid #ddd;width:100%;box-sizing:border-box}
    .row{display:flex;gap:12px}
    .col{flex:1}
    .small{width:140px}
    .muted{color:#666;font-size:13px}
    .btn{cursor:pointer}
    .btn-primary{background:#2563eb;color:#fff;border:none}
    .btn-ghost{background:transparent;border:1px solid #ddd}
    .question{padding:10px;border-radius:8px;border:1px dashed #e6e6ef;margin-bottom:8px}
    .center{text-align:center}
    .flex{display:flex;gap:8px}
    video{width:100%;max-width:300px;margin-top:10px;border:1px solid #ccc;border-radius:8px}
  </style>
</head>
<body>
  <h1>Online Forex/Stock Exam</h1>

  <!-- Password Block -->
  <div class="card" id="passwordBlock">
    <h2>Enter Exam Password</h2>
    <input type="password" id="examPassword" placeholder="Enter password">
    <button class="btn btn-primary" id="checkPasswordBtn">Submit</button>
    <div id="passwordError" class="muted" style="margin-top:6px; color:red;"></div>
  </div>

  <!-- Student Portal -->
  <div class="card" id="studentPortal" style="display:none;">
    <h2>Select Student</h2>
    <select id="studentSelect"></select>
    <div style="margin-top:8px" class="flex">
      <button class="btn btn-primary" id="startExamBtn">Start Exam</button>
    </div>

    <!-- Camera Block -->
    <div id="cameraBlock" style="display:none; margin-top:12px;">
      <h3>Enable Camera & Microphone</h3>
      <video id="video" autoplay playsinline></video>
      <button class="btn btn-primary" id="cameraAllowBtn" style="margin-top:8px;">Allow & Continue</button>
    </div>

    <!-- Exam Block -->
    <div id="examBlock" style="display:none; margin-top:12px;">
      <div class="center muted" id="timer">Time left: --:--</div>
      <div id="questionsContainer"></div>
      <div style="margin-top:10px" class="flex">
        <button class="btn btn-primary" id="submitBtn">Submit Answers</button>
      </div>
    </div>
  </div>

<script>
// Students list
const students = ['Anant Shukla','Sujal Shukla','Siya Sharda',''];
const studentSelect = document.getElementById('studentSelect');
students.forEach((s,i)=> studentSelect.innerHTML += `<option value='${i}'>${s || '--Empty Slot--'}</option>`);

// Password check
const passwordBlock = document.getElementById('passwordBlock');
const examPasswordInput = document.getElementById('examPassword');
const checkPasswordBtn = document.getElementById('checkPasswordBtn');
const passwordError = document.getElementById('passwordError');
const studentPortal = document.getElementById('studentPortal');

checkPasswordBtn.addEventListener('click', () => {
  const pwd = examPasswordInput.value.trim();
  if (pwd === 'luckyfx') {
    passwordBlock.style.display = 'none';
    studentPortal.style.display = 'block';
  } else {
    passwordError.textContent = 'Incorrect password. Try again!';
  }
});

// Start exam
const startExamBtn = document.getElementById('startExamBtn');
const cameraBlock = document.getElementById('cameraBlock');
const cameraAllowBtn = document.getElementById('cameraAllowBtn');
const video = document.getElementById('video');
const examBlock = document.getElementById('examBlock');
const questionsContainer = document.getElementById('questionsContainer');

startExamBtn.addEventListener('click',()=>{
  const idx = studentSelect.value;
  if(idx===''){alert('Select a student.'); return;}
  cameraBlock.style.display='block';
});

cameraAllowBtn.addEventListener('click',()=>{
  navigator.mediaDevices.getUserMedia({video:true,audio:true})
  .then(stream=>{
    video.srcObject = stream;
    cameraBlock.style.display='none';
    examBlock.style.display='block';
    renderQuestions();
    startTimer(30); // 30 minutes
  })
  .catch(err=>alert('Camera/Microphone access denied: '+err));
});

// Questions array
const questions = [
  {type:'mcq',q:'What does a green candle indicate?',c:['Price went down','Price went up','Market closed','No change']},
  {type:'mcq',q:'What does a red candle show?',c:['Price went up','Price went down','Candle reversed','None']},
  {type:'mcq',q:'What is a bullish trend?',c:['Price is falling','Price is rising','Price is sideways','No trade']},
  {type:'mcq',q:'What is a bearish trend?',c:['Price rising','Price falling','Candle broke high','Candle broke low']},
  {type:'mcq',q:'What is a Doji pattern?',c:['Candle with big body','Candle with small body and equal open-close','Hammer pattern','Engulfing pattern']},
  {type:'mcq',q:'What is a Bullish Engulfing pattern?',c:['Red candle covers green','Green candle covers red','Two red candles together','Doji between green candles']},
  {type:'mcq',q:'What is a Bearish Engulfing pattern?',c:['Green covers red','Red covers green','Both candles green','Candle without shadow']},
  {type:'mcq',q:'What is a Hammer pattern?',c:['Candle with long upper wick','Candle with long lower wick','Doji candle','Red candle only']},
  {type:'mcq',q:'What is Resistance?',c:['A level where price falls again','A level where price rises','A sideways level','None']},
  {type:'mcq',q:'What is Support?',c:['Where price falls','Where price bounces up','Candle reversal','Top of market']},
  {type:'mcq',q:'What is Breakout?',c:['Price moves above resistance or below support','Candle closes inside range','Candle reverses','Market is closed']},
  {type:'mcq',q:'What is Volume in trading?',c:['Candle height','Total traded quantity','Candle color','Market noise']},
  {type:'mcq',q:'What is a Shooting Star?',c:['Candle with long upper wick, small body','Candle with long lower wick','Candle with no wick','Candle with equal wick']},
  {type:'mcq',q:'What is a Trendline?',c:['A line showing random data','A line joining highs or lows','Moving average','Bollinger band']},
  {type:'mcq',q:'What does “forex” mean?',c:['Foreign Exchange Market','Food Exchange','Future Exchange','None']},
  {type:'short',q:'What is a candlestick chart?'},
  {type:'short',q:'Explain the meaning of bullish and bearish.'},
  {type:'short',q:'What happens when a candle reverses?'},
  {type:'short',q:'What is Support?'},
  {type:'short',q:'What is Resistance?'},
  {type:'short',q:'Define a Bullish Engulfing pattern.'},
  {type:'short',q:'Define a Bearish Engulfing pattern.'},
  {type:'short',q:'What is a Doji and what does it show?'},
  {type:'short',q:'What is a Hammer pattern?'},
  {type:'short',q:'What is a Shooting Star pattern?'},
  {type:'short',q:'What is Breakout in trading?'},
  {type:'short',q:'What is Volume and why is it important?'},
  {type:'short',q:'What is a Trendline used for?'},
  {type:'short',q:'What is a Pullback in trading?'},
  {type:'short',q:'Write two stock names, two crypto names, and two forex pairs.'}
];

function renderQuestions(){
  questionsContainer.innerHTML='';
  questions.forEach((q,i)=>{
    const div = document.createElement('div'); div.className='question';
    const title = document.createElement('div'); title.innerHTML = `<strong>Q${i+1}.</strong> ${q.q}`; div.appendChild(title);
    if(q.type==='mcq'){
      q.c.forEach((c,j)=>{
        const lab = document.createElement('label');
        lab.innerHTML=`<input type='radio' name='q${i}' value='${j}'> ${String.fromCharCode(65+j)}) ${c}`;
        div.appendChild(lab);
      });
    } else {
      const ta = document.createElement('textarea'); ta.rows=2; ta.id=`q${i}_sa`; div.appendChild(ta);
    }
    questionsContainer.appendChild(div);
  });
}

// Timer
let endTime, timerInterval;
function startTimer(minutes){
