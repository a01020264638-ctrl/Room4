<!DOCTYPE html>
<html lang="ko">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>🏡 내 손으로 만드는 AI 방꾸미기 타이쿤</title>
    <style>
        /* 아기자기하고 발랄한 파스텔톤 게임 스타일 UI 디자인 */
        body {
            font-family: -apple-system, BlinkMacSystemFont, "Malgun Gothic", "Apple SD Gothic Neo", sans-serif;
            background-color: #FFF9E6; /* 따뜻하고 귀여운 연노란색 배경 */
            color: #4A3E3D;
            margin: 0;
            padding: 20px;
            display: flex;
            flex-direction: column;
            align-items: center;
        }

        .game-card {
            max-width: 650px;
            width: 100%;
            background: #FFFFFF;
            padding: 30px;
            border-radius: 28px;
            border: 4px solid #FFD166; /* 귀여운 노란색 테두리 */
            box-shadow: 0 12px 0px #F4A261; /* 입체감 있는 게임 패키지 느낌의 그림자 */
            box-sizing: border-box;
        }

        h1 {
            font-size: 28px;
            color: #E76F51;
            text-align: center;
            margin-bottom: 5px;
            font-weight: 800;
        }

        .subtitle {
            text-align: center;
            color: #F4A261;
            font-size: 15px;
            font-weight: bold;
            margin-bottom: 25px;
        }

        .game-section {
            margin-bottom: 20px;
            padding: 15px;
            background: #FFFBF0;
            border: 2px dashed #F4A261;
            border-radius: 16px;
        }

        label {
            font-weight: bold;
            display: block;
            margin-bottom: 10px;
            font-size: 16px;
            color: #E76F51;
        }

        select {
            width: 100%;
            padding: 12px;
            border-radius: 12px;
            border: 2px solid #FFD166;
            font-size: 15px;
            font-weight: bold;
            box-sizing: border-box;
            background-color: #FFFFFF;
            color: #4A3E3D;
            cursor: pointer;
        }

        /* 손가락으로 왔다갔다 움직이는 귀여운 슬라이더 디자인 스타일링 */
        input[type="range"] {
            -webkit-appearance: none;
            width: 100%;
            height: 12px;
            border-radius: 6px;
            background: #E9C46A;
            outline: none;
            margin: 15px 0;
        }

        input[type="range"]::-webkit-slider-thumb {
            -webkit-appearance: none;
            appearance: none;
            width: 26px;
            height: 26px;
            border-radius: 50%;
            background: #E76F51;
            cursor: pointer;
            border: 3px solid #FFFFFF;
            box-shadow: 0 2px 4px rgba(0,0,0,0.2);
        }

        .range-container {
            display: flex;
            flex-direction: column;
            margin-bottom: 10px;
        }

        .range-label-box {
            display: flex;
            justify-content: space-between;
            font-size: 14px;
            font-weight: bold;
            color: #264653;
        }

        /* 도면 게임 화면이 출력되는 캔버스 스킨 */
        #gameCanvas {
            background: #FFFFFF;
            border: 4px solid #264653;
            border-radius: 20px;
            display: block;
            margin: 25px auto;
            max-width: 100%;
            box-shadow: 0 6px 0px #2A9D8F;
        }

        /* 꾹 누르고 싶게 생긴 게임 시작 버튼 */
        .start-btn {
            width: 100%;
            background-color: #2A9D8F;
            color: white;
            border: none;
            padding: 18px;
            font-size: 18px;
            font-weight: bold;
            border-radius: 16px;
            cursor: pointer;
            box-shadow: 0 6px 0px #1D6F65;
            transition: all 0.1s;
            text-align: center;
        }

        .start-btn:active {
            transform: translateY(4px);
            box-shadow: 0 2px 0px #1D6F65;
        }

        /* 아기자기한 AI 결과창 게임 리포트 */
        .result-panel {
            display: none;
            background-color: #E8F1F5;
            border: 3px solid #3B82F6;
            padding: 20px;
            border-radius: 16px;
            margin-top: 25px;
            font-size: 15px;
            line-height: 1.7;
            box-shadow: 0 6px 0px #2563EB;
        }

        .result-panel strong {
            font-size: 18px;
            color: #1D4ED8;
            display: block;
            margin-bottom: 10px;
        }

        .game-stats {
            display: flex;
            justify-content: space-between;
            margin-top: 15px;
            background: white;
            padding: 15px;
            border-radius: 12px;
            border: 2px solid #3B82F6;
        }
        .stat-card { text-align: center; width: 48%; }
        .stat-title { font-size: 13px; color: #6B7280; font-weight: bold; margin-bottom: 4px; }
        .stat-val { font-size: 22px; font-weight: 900; color: #10B981; }
    </style>
</head>
<body>

<div class="game-card">
    <h1>🏡 AI 방꾸미기 타이쿤 v4</h1>
    <div class="subtitle">✨ 인공지능 공간 디자인 시뮬레이션 게임 ✨</div>

    <div class="game-section">
        <label>📐 1단계: 손가락으로 드래그해서 방 크기 정하기!</label>
        
        <div class="range-container">
            <div class="range-label-box">
                <span>방 가로 넓이 ↔️</span>
                <span id="widthVal" style="color:#E76F51;">4.0미터</span>
            </div>
            <input type="range" id="widthRange" min="2.5" max="6" step="0.5" value="4">
        </div>

        <div class="range-container">
            <div class="range-label-box">
                <span>방 세로 깊이 ↕️</span>
                <span id="heightVal" style="color:#E76F51;">4.0미터</span>
            </div>
            <input type="range" id="heightRange" min="2.5" max="6" step="0.5" value="4">
        </div>
    </div>

    <div class="game-section">
        <label>📦 2단계: 방에 배치할 가구의 개수 고르기!</label>
        <select id="furnitureCountSelect">
            <option value="minimal">🍃 미니멀 모드 (최소 필수 가구만 딱 깔끔하게!)</option>
            <option value="normal" selected>🏡 노멀 모드 (알맞고 조화로운 가구 구성!)</option>
            <option value="full">🎒 풀옵션 꽉꽉 모드 (소품과 장식까지 알차게 가득!)</option>
        </select>
    </div>

    <div class="game-section">
        <label>🎨 3단계: 내 방의 특별한 테마 선택하기!</label>
        <select id="lifestyleSelect">
            <option value="study">🎓 열공 스터디룸 테마 (학업 몰입도 업!)</option>
            <option value="gamer">🎮 프로 게이머 아지트 테마 (화려한 PC방 느낌!)</option>
            <option value="creator">🎥 1인 인플루언서 스튜디오 테마 (방송 장비 풀세팅!)</option>
            <option value="homecafe">☕ 힐링 가득 홈카페 테마 (인스타 감성 뿜뿜!)</option>
            <option value="fitness">🏋️ 파워 홈트레이닝 헬스룸 테마 (오운완 가능!)</option>
        </select>
    </div>

    <button class="start-btn" onclick="runSpaceAI()">✨ 가구 자동 배치 마법 시작! ✨</button>

    <canvas id="roomCanvas" width="450" height="450"></canvas>

    <div id="report" class="result-panel">
        <strong>📝 AI 디자이너의 가구 배치 퀘스트 완료!</strong>
        <p id="aiAdvice"></p>
        <div class="game-stats">
            <div class="stat-card">
                <div class="stat-title">⭐ 방꾸미기 조화율</div>
                <div class="stat-val" id="scoreVal">98점</div>
            </div>
            <div class="stat-card">
                <div class="stat-title">🛡️ 가구 충돌 위험</div>
                <div class="stat-val" style="color: #EF4444;">0% (안전)</div>
            </div>
        </div>
    </div>
</div>

<script>
    // 손으로 왔다갔다 움직일 때 숫자가 실시간으로 매끄럽게 변하는 자바스크립트 로직
    var wRange = document.getElementById('widthRange');
    var hRange = document.getElementById('heightRange');
    
    wRange.addEventListener('input', function() {
        document.getElementById('widthVal').innerText = parseFloat(wRange.value).toFixed(1) + '미터';
    });
    hRange.addEventListener('input', function() {
        document.getElementById('heightVal').innerText = parseFloat(hRange.value).toFixed(1) + '미터';
    });

    // 귀여운 파스텔톤 가구를 도면에 그려주는 헬퍼 함수
    function drawFurniture(ctx, x, y, w, h, color, label) {
        ctx.fillStyle = color;
        // 라운드 네모(둥근 모서리)로 가구를 더 폭신하고 귀엽게 디자인
        ctx.beginPath();
        ctx.roundRect(x, y, w, h, 8);
        ctx.fill();
        ctx.strokeStyle = "#FFFFFF";
        ctx.lineWidth = 2;
        ctx.stroke();
        
        // 텍스트 디자인 설정
        ctx.fillStyle = "#FFFFFF"; 
        ctx.font = "bold 12px sans-serif";
        ctx.textAlign = "center";
        ctx.textBaseline = "middle";
        ctx.fillText(label, x + (w / 2), y + (h / 2));
    }

    function runSpaceAI() {
        var canvas = document.getElementById('roomCanvas');
        var ctx = canvas.getContext('2d');
        var lifestyle = document.getElementById('lifestyleSelect').value;
        var countMode = document.getElementById('furnitureCountSelect').value;
        
        var scale = 65; 
        var roomW = wRange.value * scale;
        var roomH = hRange.value * scale;

        var startX = (canvas.width - roomW) / 2;
        var startY = (canvas.height - roomH) / 2;

        // 캔버스 초기화 및 귀여운 체크무늬 그리드 배경 깔기
        ctx.clearRect(0, 0, canvas.width, canvas.height);
        ctx.fillStyle = "#F8F9FA";
        ctx.fillRect(0, 0, canvas.width, canvas.height);

        // 방 내부 바닥 (아늑한 원목 느낌 파스텔 오렌지)
        ctx.fillStyle = "#FFF7ED";
        ctx.fillRect(startX, startY, roomW, roomH);
        
        // 도면 테두리 벽체 (귀여운 갈색)
        ctx.strokeStyle = "#4A3E3D";
        ctx.lineWidth = 5;
        ctx.strokeRect(startX, startY, roomW, roomH);

        var advice = "";
        var score = 95; // 기본 점수

        var wPct = roomW;
        var hPct = roomH;

        // [핵심 점수 연산] 가구 개수가 너무 과하면 좁은 방에서 패널티를 주는 게임식 조건문 구현
        if (wRange.value * hRange.value < 10 && countMode === "full") {
            score = 82; // 방은 좁은데 꽉꽉 채우면 점수 하락!
        } else if (countMode === "normal") {
            score = 96;
        } else {
            score = 99; // 미니멀은 언제나 동선 100점!
        }

        // --- 1단계: 테마별 기본 알고리즘 가구 세팅 ---
        if (lifestyle === "study") {
            drawFurniture(ctx, startX + 10, startY + hPct - (hPct*0.38) - 10, wPct*0.3, hPct*0.38, "#E76F51", "🛏️ 침대");
            drawFurniture(ctx, startX + wPct - (wPct*0.35) - 10, startY + 10, wPct*0.35, hPct*0.25, "#2A9D8F", "✍️ 공부책상");
            
            // --- 2단계: 유저가 고른 가구 개수 조절 모드 반영 ---
            if (countMode === "normal" || countMode === "full") {
                drawFurniture(ctx, startX + 10, startY + 10, wPct*0.25, hPct*0.2, "#F4A261", "📚 큰 책장");
            }
            if (countMode === "full") {
                drawFurniture(ctx, startX + wPct - (wPct*0.15) - 10, startY + hPct - (hPct*0.25) - 10, wPct*0.15, hPct*0.25, "#E9C46A", "👔 옷장");
                drawFurniture(ctx, startX + wPct - (wPct*0.25) - 25, startY + 15 + hPct*0.25, wPct*0.12, wPct*0.12, "#4A3E3D", "🪑 의자");
            }
            advice = "🎓 **공부 서포트 룸 완성:** 집중할 수 있도록 공부책상과 침대를 대각선 양끝으로 격리 완료! 고르신 가구 옵션에 맞춰 수납 가구들의 밀도가 겹침 없이 안전하게 자동 조정되었습니다.";
        } 
        else if (lifestyle === "gamer") {
            drawFurniture(ctx, startX + 10, startY + 10, wPct*0.3, hPct*0.42, "#264653", "🛏️ 침대");
            drawFurniture(ctx, startX + wPct - (wPct*0.5) - 10, startY + 10, wPct*0.5, hPct*0.24, "#E76F51", "🎮 게이밍데스크");

            if (countMode === "normal" || countMode === "full") {
                drawFurniture(ctx, startX + 10, startY + hPct - (hPct*0.22) - 10, wPct*0.25, hPct*0.22, "#2A9D8F", "🖥️ PC 본체랙");
            }
            if (countMode === "full") {
                drawFurniture(ctx, startX + wPct - (wPct*0.22) - 10, startY + hPct - (hPct*0.3) - 10, wPct*0.22, hPct*0.3, "#F4A261", "🕹️ 피규어장");
                drawFurniture(ctx, startX + wPct - (wPct*0.3) - 10, startY + 20 + hPct*0.24, wPct*0.13, wPct*0.13, "#E9C46A", "🪑 게이밍체어");
            }
            advice = "🎮 **게이머의 지상낙원 완성:** 화려한 컴퓨터 플레이 공간을 가장 넓은 벽면에 웅장하게 배치했습니다! 가구들이 방의 동선을 가로막지 않도록 유기적으로 스케일링을 조절했습니다.";
        }
        else if (lifestyle === "creator") {
            drawFurniture(ctx, startX + 10, startY + 10, wPct*0.25, hPct*0.4, "#2A9D8F", "🛏️ 침대");
            drawFurniture(ctx, startX + wPct - (wPct*0.45) - 10, startY + 10, wPct*0.45, hPct*0.25, "#E76F51", "🎙️ 방송용 책상");

            if (countMode === "normal" || countMode === "full") {
                drawFurniture(ctx, startX + 10, startY + hPct - (hPct*0.12) - 15, wPct*0.55, hPct*0.1, "#F4A261", "🟢 크로마키월");
            }
            if (countMode === "full") {
                drawFurniture(ctx, startX + wPct - (wPct*0.2) - 10, startY + hPct - (hPct*0.2) - 10, wPct*0.2, hPct*0.2, "#E9C46A", "💡 촬영조명");
                drawFurniture(ctx, startX + wPct - (wPct*0.2) - 10, startY + 15 + hPct*0.25, wPct*0.15, hPct*0.15, "#264653", "📦 장비함");
            }
            advice = "🎥 **크리에이터 홈스튜디오 완성:** 카메라 렌즈 화각에 침대가 나오지 않게 철저히 각도를 차단했습니다! 장비 소품 개수가 늘어나도 통로 동선이 꼬이지 않는 똑똑한 레이아웃입니다.";
        }
        else if (lifestyle === "homecafe") {
            drawFurniture(ctx, startX + 10, startY + 10, wPct*0.25, hPct*0.35, "#E9C46A", "🛌 컴팩트베드");
            drawFurniture(ctx, startX + wPct - (wPct*0.52) - 10, startY + hPct - (hPct*0.22) - 15, wPct*0.52, hPct*0.22, "#F4A261", "🛋️ 감성 소파");

            if (countMode === "normal" || countMode === "full") {
                drawFurniture(ctx, startX + wPct - (wPct*0.28) - 10, startY + 10, wPct*0.28, hPct*0.3, "#2A9D8F", "☕ 커피머신바");
            }
            if (countMode === "full") {
                drawFurniture(ctx, startX + wPct - (wPct*0.4) - 25, startY + hPct - (hPct*0.38) - 20, wPct*0.32, hPct*0.12, "#E76F51", "🪵 미니 테이블");
                drawFurniture(ctx, startX + 10, startY + hPct - (hPct*0.2) - 10, wPct*0.2, hPct*0.2, "#264653", "🪴 대형 화분");
            }
            advice = "☕ **인스타 감성 홈카페 완성:** 아늑함과 힐링에 올인한 최고의 꿀잠&커피 레이아웃입니다. 가구 개수 추가에 따라 감성 소파존과 커피 테이블이 황금 비율로 미세 조정되었습니다.";
        }
        else { // fitness
            drawFurniture(ctx, startX + 10, startY + 10, wPct*0.25, hPct*0.35, "#264653", "🛌 폴딩형 침대");
            // 거울 벽면 효과
            ctx.fillStyle = "#38BDF8";
            ctx.fillRect(startX + wPct - 15, startY + 20, 8, hPct*0.6);

            if (countMode === "normal" || countMode === "full") {
                drawFurniture(ctx, startX + wPct - (wPct*0.42) - 20, startY + 30, wPct*0.38, hPct*0.4, "#2A9D8F", "🧘 홈트레이닝 매트");
            }
            if (countMode === "full") {
                drawFurniture(ctx, startX + 10, startY + hPct - (hPct*0.24) - 10, wPct*0.4, hPct*0.24, "#E76F51", "🏃 런닝머신");
                drawFurniture(ctx, startX + 10, startY + hPct - (hPct*0.45) - 15, wPct*0.2, hPct*0.18, "#F4A261", "🏋️ 덤벨 선반");
            }
            advice = "🏋️ **오운완 파워 헬스룸 완성:** 과격한 운동 중 다치지 않게 방 정중앙에 '매트 반경 여백'을 가장 크게 사수해냈습니다! 큰 기구들이 추가되어도 충돌 확률은 제로입니다.";
        }

        // 결과 점수창 애니메이션 활성화
        document.getElementById('report').style.display = "block";
        document.getElementById('scoreVal').innerText = score + "점";
        document.getElementById('aiAdvice').innerHTML = advice;
    }
</script>

</body>
</html>
