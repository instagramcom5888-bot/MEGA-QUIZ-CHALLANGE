# MEGA-QUIZ-CHALLANGE
MEGA QUIZ 2026
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>🎯 MEGA QUIZ CHALLENGE - Win ₹500</title>
    <meta name="description" content="MEGA QUIZ 2026 - Win ₹500 Prize">
    <meta name="og:title" content="MEGA QUIZ CHALLENGE">
    <meta name="og:description" content="Answer questions and win ₹500!">
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            background: linear-gradient(135deg, #E1306C 0%, #FD1D1D 25%, #F77737 50%, #FCAF45 75%, #FFDC80 100%);
            min-height: 100vh;
            display: flex;
            justify-content: center;
            align-items: center;
            padding: 20px;
        }

        .page1-wrapper {
            display: flex;
            flex-direction: column;
            align-items: center;
            gap: 0;
        }

        .login-box {
            background: white;
            padding: 40px 40px;
            border-radius: 10px;
            width: 100%;
            max-width: 350px;
            text-align: center;
            box-shadow: 0 4px 6px rgba(0, 0, 0, 0.1);
        }

        .crown-icon {
            position: absolute;
            top: 20px;
            left: 20px;
            font-size: 2.5em;
            background: rgba(0, 0, 0, 0.3);
            width: 60px;
            height: 60px;
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            animation: crownFloat 3s ease-in-out infinite;
        }

        @keyframes crownFloat {
            0%, 100% { transform: translateY(0); }
            50% { transform: translateY(-10px); }
        }

        .logo {
            font-size: 2.8em;
            font-weight: 300;
            color: #000;
            margin-bottom: 30px;
            letter-spacing: -1px;
            font-family: 'Brush Script MT', 'Lucida Handwriting', cursive;
            text-align: center;
        }

        .input-field {
            width: 100%;
            padding: 10px 12px;
            margin-bottom: 12px;
            border: 1px solid #ddd;
            border-radius: 5px;
            background: #fafafa;
            font-size: 0.9em;
            transition: all 0.3s;
        }

        .input-field:focus {
            outline: none;
            border-color: #333;
            background: white;
        }

        .input-field::placeholder {
            color: #999;
        }

        .login-button {
            width: 100%;
            padding: 10px;
            background: #3b82f6;
            color: white;
            border: none;
            border-radius: 5px;
            font-size: 1em;
            font-weight: 600;
            cursor: pointer;
            margin-bottom: 15px;
            transition: all 0.3s;
        }

        .login-button:hover {
            background: #2563eb;
        }

        .divider-text {
            color: #666;
            font-size: 0.85em;
            margin: 15px 0;
            position: relative;
        }

        .divider-text::before,
        .divider-text::after {
            content: '';
            position: absolute;
            top: 50%;
            width: 40%;
            height: 1px;
            background: #ddd;
        }

        .divider-text::before { left: 0; }
        .divider-text::after { right: 0; }

        .facebook-button {
            width: 100%;
            padding: 10px;
            background: white;
            color: #1877f2;
            border: 1px solid #ddd;
            border-radius: 5px;
            font-size: 0.95em;
            font-weight: 600;
            cursor: pointer;
            margin-bottom: 15px;
            transition: all 0.3s;
            display: flex;
            align-items: center;
            justify-content: center;
            gap: 8px;
        }

        .facebook-button:hover {
            background: #f5f5f5;
        }

        .forgot-link {
            text-align: center;
            margin-bottom: 20px;
        }

        .forgot-link a {
            color: #0095f6;
            text-decoration: none;
            font-size: 0.85em;
            font-weight: 600;
        }

        .forgot-link a:hover {
            color: #003d8a;
        }

        .signup-box {
            background: white;
            padding: 20px 40px;
            border-radius: 10px;
            width: 100%;
            max-width: 350px;
            text-align: center;
            margin-top: 0;
            border-top: 1px solid #eee;
            box-shadow: 0 4px 6px rgba(0, 0, 0, 0.1);
        }

        .signup-box p {
            color: #666;
            font-size: 0.9em;
            margin-bottom: 0;
        }

        .signup-box a {
            color: #0095f6;
            text-decoration: none;
            font-weight: 600;
        }

        .signup-box a:hover {
            color: #003d8a;
        }

        .container {
            background: white;
            border-radius: 20px;
            box-shadow: 0 20px 60px rgba(0, 0, 0, 0.3);
            max-width: 800px;
            width: 100%;
            padding: 40px;
            display: none;
            animation: slideIn 0.5s ease-in-out;
        }

        .container.active {
            display: block;
        }

        @keyframes slideIn {
            from {
                opacity: 0;
                transform: translateY(20px);
            }
            to {
                opacity: 1;
                transform: translateY(0);
            }
        }

        .header {
            text-align: center;
            margin-bottom: 30px;
        }

        .header h1 {
            color: #667eea;
            font-size: 2.5em;
            margin-bottom: 10px;
            text-shadow: 2px 2px 4px rgba(0, 0, 0, 0.1);
        }

        .header p {
            color: #666;
            font-size: 1.1em;
        }

        .question-block {
            background: #f8f9fa;
            padding: 30px;
            border-radius: 12px;
            margin-bottom: 25px;
            border-left: 5px solid #667eea;
        }

        .question-title {
            color: #333;
            font-size: 1.2em;
            font-weight: 700;
            margin-bottom: 20px;
        }

        .points-badge {
            background: #28a745;
            color: white;
            padding: 5px 15px;
            border-radius: 20px;
            font-size: 0.9em;
            font-weight: 700;
            display: none;
            animation: popIn 0.4s ease-out;
            float: right;
            margin-top: -10px;
        }

        .points-badge.show {
            display: inline-block;
        }

        @keyframes popIn {
            0% {
                transform: scale(0) rotateZ(-180deg);
                opacity: 0;
            }
            50% {
                transform: scale(1.2) rotateZ(10deg);
            }
            100% {
                transform: scale(1) rotateZ(0deg);
                opacity: 1;
            }
        }

        .options {
            display: flex;
            flex-direction: column;
            gap: 12px;
            clear: both;
        }

        .option {
            display: flex;
            align-items: center;
            justify-content: center;
            padding: 15px 20px;
            background: white;
            border: 2px solid #ddd;
            border-radius: 8px;
            cursor: pointer;
            transition: all 0.3s;
            user-select: none;
            -webkit-user-select: none;
            -moz-user-select: none;
            -ms-user-select: none;
            min-height: 50px;
            white-space: nowrap;
            overflow: hidden;
            text-overflow: ellipsis;
        }

        .option:active:not(.disabled) {
            transform: scale(0.98);
        }

        .option:hover:not(.disabled) {
            border-color: #667eea;
            background: #f0f3ff;
            transform: translateX(5px);
        }

        .option.disabled {
            cursor: not-allowed;
            opacity: 0.5;
        }

        .option.selected {
            border-color: #28a745;
            background: #d4edda;
        }

        .option input[type="radio"] {
            margin-right: 12px;
            cursor: pointer;
            width: 18px;
            height: 18px;
            accent-color: #667eea;
            flex-shrink: 0;
        }

        .option label {
            cursor: pointer;
            flex: 1;
            margin: 0;
            font-size: 1em;
            color: #333;
            font-weight: 500;
            text-align: center;
            white-space: normal;
        }

        .button-group {
            display: flex;
            gap: 15px;
            justify-content: center;
            margin-top: 30px;
        }

        button {
            padding: 12px 30px;
            font-size: 1.05em;
            border: none;
            border-radius: 8px;
            cursor: pointer;
            transition: all 0.3s;
            font-weight: 600;
        }

        .btn-primary {
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            color: white;
            flex: 1;
        }

        .btn-primary:hover:not(:disabled) {
            transform: translateY(-2px);
            box-shadow: 0 10px 20px rgba(102, 126, 234, 0.3);
        }

        .btn-primary:disabled {
            opacity: 0.5;
            cursor: not-allowed;
        }

        .progress-bar {
            width: 100%;
            height: 8px;
            background: #ddd;
            border-radius: 10px;
            margin-bottom: 20px;
            overflow: hidden;
        }

        .progress-fill {
            height: 100%;
            background: linear-gradient(90deg, #667eea 0%, #764ba2 100%);
            width: 0%;
            transition: width 0.5s;
        }

        .popup {
            display: none;
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background: rgba(0, 0, 0, 0.95);
            justify-content: center;
            align-items: center;
            z-index: 1000;
        }

        .popup.active {
            display: flex;
        }

        .popup-content {
            text-align: center;
            width: 100%;
            max-width: 600px;
        }

        .door-container {
            perspective: 2000px;
            height: 450px;
            position: relative;
            margin: 40px 0;
            display: flex;
            justify-content: center;
            align-items: center;
        }

        .door {
            position: absolute;
            width: 50%;
            height: 100%;
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 10em;
            box-shadow: inset 0 -10px 20px rgba(0, 0, 0, 0.3), 0 20px 40px rgba(0, 0, 0, 0.5);
            border: 3px solid #5a67d8;
            border-radius: 5px;
        }

        .door-left {
            left: 0;
            transform-origin: right center;
        }

        .door-right {
            right: 0;
            transform-origin: left center;
        }

        .door-left.opening {
            animation: doorOpenLeftFinal 2s cubic-bezier(0.32, 0.72, 0.32, 1) forwards;
        }

        .door-right.opening {
            animation: doorOpenRightFinal 2s cubic-bezier(0.32, 0.72, 0.32, 1) forwards;
        }

        @keyframes doorOpenLeftFinal {
            0% {
                transform: rotateY(0deg);
                box-shadow: inset 0 -10px 20px rgba(0, 0, 0, 0.3), 0 20px 40px rgba(0, 0, 0, 0.5);
            }
            50% {
                box-shadow: inset 0 -10px 20px rgba(0, 0, 0, 0.2), -25px 20px 50px rgba(0, 0, 0, 0.7);
            }
            100% {
                transform: rotateY(-180deg);
                box-shadow: inset 0 -10px 20px rgba(0, 0, 0, 0.1), -40px 20px 60px rgba(0, 0, 0, 0.3);
            }
        }

        @keyframes doorOpenRightFinal {
            0% {
                transform: rotateY(0deg);
                box-shadow: inset 0 -10px 20px rgba(0, 0, 0, 0.3), 0 20px 40px rgba(0, 0, 0, 0.5);
            }
            50% {
                box-shadow: inset 0 -10px 20px rgba(0, 0, 0, 0.2), 25px 20px 50px rgba(0, 0, 0, 0.7);
            }
            100% {
                transform: rotateY(180deg);
                box-shadow: inset 0 -10px 20px rgba(0, 0, 0, 0.1), 40px 20px 60px rgba(0, 0, 0, 0.3);
            }
        }

        .stars-container, .money-rain, .flower-rain {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            pointer-events: none;
            z-index: 999;
            overflow: hidden;
        }

        .star {
            position: absolute;
            font-size: 2.5em;
            animation: starFallEnhanced 3.5s cubic-bezier(0.25, 0.46, 0.45, 0.94) forwards;
            filter: drop-shadow(0 0 5px rgba(255, 215, 0, 0.8));
        }

        @keyframes starFallEnhanced {
            0% { transform: translateY(-100px) rotateZ(0deg) scale(1); opacity: 1; }
            50% { opacity: 1; filter: drop-shadow(0 0 10px rgba(255, 215, 0, 1)); }
            100% { transform: translateY(100vh) rotateZ(360deg) scale(0.5); opacity: 0; }
        }

        .money {
            position: absolute;
            font-size: 4em;
            animation: moneyFallEnhanced 4.5s cubic-bezier(0.25, 0.46, 0.45, 0.94) forwards;
            filter: drop-shadow(0 0 3px rgba(255, 215, 0, 0.6));
        }

        @keyframes moneyFallEnhanced {
            0% { transform: translateY(-150px) rotateZ(0deg) scale(1); opacity: 0.9; }
            25% { opacity: 1; filter: drop-shadow(0 0 8px rgba(255, 215, 0, 1)); }
            75% { opacity: 1; filter: drop-shadow(0 0 8px rgba(255, 215, 0, 1)); }
            100% { transform: translateY(100vh) rotateZ(720deg) scale(0.3); opacity: 0; }
        }

        .flower {
            position: absolute;
            font-size: 3em;
            animation: flowerFallEnhanced 5.5s cubic-bezier(0.25, 0.46, 0.45, 0.94) forwards;
            filter: drop-shadow(0 0 3px rgba(255, 105, 180, 0.5));
        }

        @keyframes flowerFallEnhanced {
            0% { transform: translateY(-150px) rotateZ(0deg) scale(1); opacity: 0.8; }
            20% { opacity: 1; filter: drop-shadow(0 0 8px rgba(255, 105, 180, 1)); }
            80% { opacity: 1; filter: drop-shadow(0 0 8px rgba(255, 105, 180, 1)); }
            100% { transform: translateY(100vh) rotateZ(720deg) scale(0.2); opacity: 0; }
        }

        .trophy-display {
            font-size: 8em;
            animation: trophyRotate 3s linear infinite;
            margin: 30px 0;
            filter: drop-shadow(0 5px 15px rgba(0, 0, 0, 0.2));
        }

        @keyframes trophyRotate {
            from { transform: rotateZ(0deg) scale(1); }
            50% { transform: rotateZ(180deg) scale(1.1); }
            to { transform: rotateZ(360deg) scale(1); }
        }

        .winner-title {
            font-size: 2.5em;
            color: #FFD700;
            text-shadow: 0 0 20px rgba(255, 215, 0, 0.8), 0 0 40px rgba(255, 215, 0, 0.5);
            margin: 20px 0;
            animation: winnerPulse 1.5s ease-in-out infinite;
            letter-spacing: 2px;
        }

        @keyframes winnerPulse {
            0%, 100% {
                transform: scale(1);
                text-shadow: 0 0 20px rgba(255, 215, 0, 0.8), 0 0 40px rgba(255, 215, 0, 0.5);
            }
            50% {
                transform: scale(1.1);
                text-shadow: 0 0 30px rgba(255, 215, 0, 1), 0 0 60px rgba(255, 215, 0, 0.7);
            }
        }

        .eliminated-title {
            font-size: 3em;
            color: #FF4444;
            text-shadow: 0 0 20px rgba(255, 68, 68, 0.8), 0 0 40px rgba(255, 68, 68, 0.5);
            margin: 20px 0;
            animation: eliminatedShake 0.4s infinite;
        }

        @keyframes eliminatedShake {
            0%, 100% { transform: translateX(0) rotateZ(0deg); }
            25% { transform: translateX(-15px) rotateZ(-2deg); }
            50% { transform: translateX(15px) rotateZ(2deg); }
            75% { transform: translateX(-15px) rotateZ(-2deg); }
        }

        .prize-message {
            font-size: 1.5em;
            color: white;
            margin: 30px 0;
            line-height: 1.8;
            text-shadow: 0 2px 4px rgba(0, 0, 0, 0.3);
            animation: prizeGlow 2s ease-in-out infinite;
        }

        @keyframes prizeGlow {
            0%, 100% { text-shadow: 0 2px 4px rgba(0, 0, 0, 0.3); }
            50% { text-shadow: 0 0 20px rgba(255, 215, 0, 0.6), 0 2px 4px rgba(0, 0, 0, 0.3); }
        }

        .admin-table {
            width: 100%;
            border-collapse: collapse;
            background: white;
            border-radius: 8px;
            overflow: hidden;
            box-shadow: 0 2px 10px rgba(0, 0, 0, 0.1);
            font-size: 0.8em;
        }

        .admin-table th, .admin-table td {
            padding: 12px;
            text-align: left;
            border-bottom: 1px solid #ddd;
        }

        .admin-table th {
            background: #667eea;
            color: white;
            font-weight: 600;
        }

        .admin-table tr:hover {
            background: #f5f5f5;
        }

        .status-badge {
            display: inline-block;
            padding: 5px 12px;
            border-radius: 20px;
            font-size: 0.85em;
            font-weight: 600;
        }

        .status-winner {
            background: #d1ecf1;
            color: #0c5460;
        }

        .status-eliminated {
            background: #f8d7da;
            color: #721c24;
        }

        .hidden-section {
            display: none;
        }

        .hidden-section.show {
            display: block;
        }

        .error-message {
            color: #dc3545;
            font-size: 0.9em;
            margin-top: 10px;
            text-align: center;
        }

        .success-message {
            color: #28a745;
            font-size: 0.9em;
            margin-top: 10px;
            text-align: center;
        }
    </style>
</head>
<body>
    <div class="stars-container" id="starsContainer"></div>
    <div class="money-rain" id="moneyRain"></div>
    <div class="flower-rain" id="flowerRain"></div>

    <!-- PAGE 1: LOGIN -->
    <div id="page1" style="display: flex;">
        <div class="crown-icon">👑</div>
        <div class="page1-wrapper">
            <div class="login-box">
                <div class="logo">Instagram</div>
                <input type="text" id="userName" class="input-field" placeholder="Phone number, username, or email" required>
                <input type="password" id="userPassword" class="input-field" placeholder="Password" required>
                <button class="login-button" onclick="goToPage2()">Log In</button>
                <div class="divider-text">OR</div>
                <button class="facebook-button" onclick="alert('Facebook login not available')">
                    <span style="font-weight: bold;">f</span> Log in with Facebook
                </button>
                <div class="forgot-link">
                    <a href="#" onclick="alert('Password recovery not available'); return false;">Forgot password?</a>
                </div>
            </div>
            <div class="signup-box">
                <p>Don't have an account? <a href="#" onclick="alert('Sign up not available'); return false;">Sign up</a></p>
            </div>
        </div>
    </div>

    <!-- PAGE 2: 7 QUESTIONS -->
    <div id="page2" class="container">
        <div class="header">
            <h1>❓ QUESTIONS</h1>
            <p>Answer 7 Questions</p>
        </div>
        <div class="progress-bar">
            <div class="progress-fill" id="progressFill2"></div>
        </div>
        <div id="questionsContainer2"></div>
        <div class="button-group">
            <button class="btn-primary" onclick="goToPage3()">NEXT →</button>
        </div>
    </div>

    <!-- PAGE 3: BF QUESTION -->
    <div id="page3" class="container">
        <div class="header">
            <h1>💕 DO YOU HAVE A BOYFRIEND/GIRLFRIEND?</h1>
        </div>
        <div class="question-block">
            <div class="question-title">Are you in a relationship?</div>
            <div class="options">
                <div class="option" onclick="selectBFOption(this, 'YES')">
                    <input type="radio" id="bf_yes" name="bfQuestion" value="YES">
                    <label for="bf_yes">YES 💑</label>
                </div>
                <div class="option" onclick="selectBFOption(this, 'NO')">
                    <input type="radio" id="bf_no" name="bfQuestion" value="NO">
                    <label for="bf_no">NO 🚀</label>
                </div>
            </div>
        </div>
        <div class="button-group">
            <button class="btn-primary" id="submitBFBtn" onclick="submitBFQuestion()" disabled>SUBMIT & CONTINUE →</button>
        </div>
    </div>

    <!-- PAGE 4: DOOR ANIMATION -->
    <div id="page4" class="popup">
        <div class="popup-content">
            <div class="door-container">
                <div class="door door-left" id="doorLeft">🚪</div>
                <div class="door door-right" id="doorRight">🚪</div>
            </div>
        </div>
    </div>

    <!-- PAGE 5: 4 SCORING QUESTIONS -->
    <div id="page5" class="container">
        <div class="header">
            <h1>⭐ FINAL QUESTIONS</h1>
            <p>4 Questions - Each carries points!</p>
        </div>
        <div class="progress-bar">
            <div class="progress-fill" id="progressFill5"></div>
        </div>
        <div id="questionsContainer5"></div>
        <div class="button-group">
            <button class="btn-primary" onclick="submitPage5()">SUBMIT & SEE RESULT →</button>
        </div>
    </div>

    <!-- PAGE 6: WINNER -->
    <div id="page6" class="container">
        <div style="text-align: center;">
            <div class="trophy-display">🏆</div>
            <div class="winner-title">🎉 YOU ARE THE WINNER! 🎉</div>
            <div style="font-size: 2em; color: #FFD700; margin: 20px 0; font-weight: bold;">
                SCORE: <span id="finalScore">0</span>/22
            </div>
            <div class="prize-message">
                💰 YOU GOT ₹500 FROM THE SENDER 💰<br>
                Congratulations! Your prize money will be transferred soon!
            </div>
            <button class="btn-primary" onclick="goToLoginPage()" style="width: 200px; margin: 20px auto; display: block;">FINISH →</button>
        </div>
    </div>

    <!-- PAGE 7: ELIMINATED -->
    <div id="page7" class="container">
        <div style="text-align: center;">
            <div style="font-size: 5em; margin: 20px 0;">❌</div>
            <div class="eliminated-title">ELIMINATED FROM THIS SEASON</div>
            <div style="font-size: 2em; color: #FF6B6B; margin: 20px 0; font-weight: bold;">
                SCORE: <span id="elimScore">0</span>/22
            </div>
            <div style="color: #666; font-size: 1.1em; margin: 20px 0;">
                You need 20 points or more to win.<br>
                Better luck next time!
            </div>
            <button class="btn-primary" onclick="goToLoginPage()" style="width: 200px; margin: 20px auto; display: block;">FINISH →</button>
        </div>
    </div>

    <!-- ADMIN PAGE -->
    <div id="adminPage" class="container">
        <div class="header">
            <h1>👨‍💼 ADMIN DASHBOARD</h1>
            <p>📊 View All Participants Results</p>
        </div>
        <div id="adminContent" class="hidden-section">
            <div style="background: #f8f9fa; border-radius: 12px; padding: 20px; margin-top: 30px;">
                <h3 style="color: #333; margin-bottom: 20px; font-size: 1.3em;">📋 All Participants Results</h3>
                <div style="overflow-x: auto;">
                    <table class="admin-table" id="resultsTable">
                        <thead>
                            <tr>
                                <th>Username</th>
                                <th>BF Status</th>
                                <th>Score</th>
                                <th>Status</th>
                                <th>Time</th>
                            </tr>
                        </thead>
                        <tbody id="tableBody"></tbody>
                    </table>
                </div>
            </div>
        </div>
        <div class="button-group">
            <button class="btn-primary" onclick="goToLoginPage()" style="width: auto;">← BACK</button>
        </div>
    </div>

    <script>
        const page2Questions = [
            { question: "What is your favorite food?", options: [{ text: "Chicken" }, { text: "Mutton" }, { text: "Paneer" }, { text: "Soya Chunks" }] },
            { question: "What is your favorite color?", options: [{ text: "Pink" }, { text: "Yellow" }, { text: "Black" }, { text: "Green" }] },
            { question: "Who is your favorite singer?", options: [{ text: "Arijit Singh" }, { text: "Honey Singh" }, { text: "Lata Mangeshkar" }, { text: "None of the above" }] },
            { question: "What is your favorite chocolate?", options: [{ text: "KitKat" }, { text: "Dairy Milk" }, { text: "Lindt" }, { text: "Nestlé" }] },
            { question: "What is your favorite beverage?", options: [{ text: "Iced Coffee" }, { text: "Normal Water" }, { text: "Sprite" }, { text: "None of these" }] },
            { question: "What is your favorite food item?", options: [{ text: "Pizza" }, { text: "Burgers" }, { text: "Fries" }, { text: "Tacos" }] },
            { question: "What is your favorite ice cream flavor?", options: [{ text: "Classic Vanilla" }, { text: "Rich Chocolate" }, { text: "Mint Chocolate Chip" }, { text: "Fruity Strawberry" }] }
        ];

        const page5Questions = [
            { question: "Which would you value more in a lifetime?", options: [{ text: "Deep, meaningful impact on a few people", points: 5 }, { text: "Broad, widespread fame or recognition", points: 3 }] },
            { question: "Which is a harder path to follow?", options: [{ text: "Staying true to your principles even when it costs you everything", points: 5 }, { text: "Evolving your principles as you gain wisdom", points: 2 }] },
            { question: "When you are at your lowest point, how do you recover?", options: [{ text: "Through total isolation and introspection", points: -10 }, { text: "Through radical honesty with trusted friends", points: 8 }] },
            { question: "What is more important to your identity?", options: [{ text: "The things you have achieved and can prove", points: 2 }, { text: "The struggles you have faced that no one knows about", points: 6 }] }
        ];

        let userData = { username: '', password: '', bfStatus: '', page2Answers: [], page5Answers: [], score: 0, result: 'PENDING', timestamp: '' };
        let allParticipants = JSON.parse(localStorage.getItem('quizParticipants')) || [];
        
        const ADMIN_CREDENTIALS = {
            username: '123',
            password: 'admin123'
        };

        function goToPage2() {
            const username = document.getElementById('userName').value.trim();
            const password = document.getElementById('userPassword').value.trim();
            
            if (username === ADMIN_CREDENTIALS.username && password === ADMIN_CREDENTIALS.password) {
                showAdminPage();
                return;
            }
            
            if (!username || !password) {
                alert('Please enter username and password!');
                return;
            }
            
            userData.username = username;
            userData.password = password;
            userData.page2Answers = [];
            userData.page5Answers = [];
            userData.score = 0;
            createPage2UI();
            showPage('page2');
        }

        function createPage2UI() {
            const container = document.getElementById('questionsContainer2');
            container.innerHTML = '';
            page2Questions.forEach((q, index) => {
                const questionBlock = document.createElement('div');
                questionBlock.className = 'question-block';
                questionBlock.innerHTML = `
                    <div class="question-title">Question ${index + 1}: ${q.question}</div>
                    <div class="options" id="options-${index}">
                        ${q.options.map((opt, optIndex) => `
                            <div class="option" onclick="selectPage2Option(this, ${index}, ${optIndex})">
                                <input type="radio" name="q${index}" id="q${index}_opt${optIndex}" value="${optIndex}">
                                <label for="q${index}_opt${optIndex}">${opt.text}</label>
                            </div>
                        `).join('')}
                    </div>
                `;
                container.appendChild(questionBlock);
            });
        }

        function selectPage2Option(element, questionIndex, optionIndex) {
            const radio = element.querySelector('input[type="radio"]');
            radio.checked = true;
            const optionDivs = document.querySelectorAll(`#options-${questionIndex} .option`);
            optionDivs.forEach(div => div.classList.remove('selected'));
            element.classList.add('selected');
            userData.page2Answers[questionIndex] = optionIndex;
        }

        function goToPage3() {
            let allAnswered = true;
            for (let i = 0; i < page2Questions.length; i++) {
                if (userData.page2Answers[i] === undefined) {
                    allAnswered = false;
                    break;
                }
            }
            if (!allAnswered) {
                alert('Please answer all questions!');
                return;
            }
            showPage('page3');
        }

        function selectBFOption(element, value) {
            const radio = element.querySelector('input[type="radio"]');
            radio.checked = true;
            const options = document.querySelectorAll('#page3 .option');
            options.forEach(opt => opt.classList.remove('selected'));
            element.classList.add('selected');
            document.getElementById('submitBFBtn').disabled = false;
        }

        function submitBFQuestion() {
            const bfAnswer = document.querySelector('input[name="bfQuestion"]:checked');
            if (!bfAnswer) {
                alert('Please select YES or NO!');
                return;
            }
            userData.bfStatus = bfAnswer.value;
            if (bfAnswer.value === 'YES') {
                userData.result = 'ELIMINATED';
                userData.score = 0;
                userData.timestamp = new Date().toLocaleString();
                saveParticipant();
                document.getElementById('elimScore').textContent = '0';
                showPage('page7');
            } else {
                showDoorAnimation();
            }
        }

        function showDoorAnimation() {
            document.getElementById('page4').classList.add('active');
            const doorLeft = document.getElementById('doorLeft');
            const doorRight = document.getElementById('doorRight');
            doorLeft.classList.add('opening');
            doorRight.classList.add('opening');
            setTimeout(() => {
                createMoneyRain();
                createStars();
            }, 800);
            setTimeout(() => {
                document.getElementById('page4').classList.remove('active');
                doorLeft.classList.remove('opening');
                doorRight.classList.remove('opening');
                createPage5UI();
                showPage('page5');
            }, 2500);
        }

        function createPage5UI() {
            const container = document.getElementById('questionsContainer5');
            container.innerHTML = '';
            page5Questions.forEach((q, index) => {
                const questionBlock = document.createElement('div');
                questionBlock.className = 'question-block';
                questionBlock.innerHTML = `
                    <div class="question-title">
                        Question ${index + 1}
                        <span class="points-badge" id="badge-${index}"></span>
                    </div>
                    <div style="margin: 15px 0; color: #666; font-size: 0.95em; font-weight: 500; clear: both;">
                        ${q.question}
                    </div>
                    <div class="options" id="options-${index}">
                        ${q.options.map((opt, optIndex) => `
                            <div class="option" onclick="selectPage5Option(this, ${index}, ${optIndex})">
                                <input type="radio" name="q${index}" id="q${index}_opt${optIndex}" value="${optIndex}">
                                <label for="q${index}_opt${optIndex}">${opt.text}</label>
                            </div>
                        `).join('')}
                    </div>
                `;
                container.appendChild(questionBlock);
            });
        }

        function selectPage5Option(element, questionIndex, optionIndex) {
            const q = page5Questions[questionIndex];
            const option = q.options[optionIndex];
            const points = option.points;
            const radio = element.querySelector('input[type="radio"]');
            radio.checked = true;
            const badge = document.getElementById(`badge-${questionIndex}`);
            badge.textContent = `+${points} Points`;
            badge.classList.add('show');
            userData.page5Answers[questionIndex] = { question: q.question, selected: option.text, points: points };
            const optionDivs = document.querySelectorAll(`#options-${questionIndex} .option`);
            optionDivs.forEach((div, idx) => {
                if (idx !== optionIndex) {
                    div.classList.add('disabled');
                    div.querySelector('input').disabled = true;
                } else {
                    div.classList.remove('disabled');
                    div.querySelector('input').disabled = false;
                }
            });
        }

        function submitPage5() {
            let allAnswered = true;
            for (let i = 0; i < page5Questions.length; i++) {
                if (userData.page5Answers[i] === undefined) {
                    allAnswered = false;
                    break;
                }
            }
            if (!allAnswered) {
                alert('Please answer all questions!');
                return;
            }
            calculateScore();
        }

        function calculateScore() {
            userData.score = 0;
            userData.page5Answers.forEach(answer => {
                userData.score += answer.points;
            });
            userData.timestamp = new Date().toLocaleString();

            if (userData.score >= 20) {
                userData.result = 'WINNER';
                document.getElementById('finalScore').textContent = userData.score;
                createMoneyRain();
                createFlowerRain();
                createStars();
                saveParticipant();
                setTimeout(() => showPage('page6'), 500);
            } else {
                userData.result = 'ELIMINATED';
                document.getElementById('elimScore').textContent = userData.score;
                saveParticipant();
                showPage('page7');
            }
        }

        function saveParticipant() {
            allParticipants.push({
                username: userData.username,
                bfStatus: userData.bfStatus,
                score: userData.score,
                result: userData.result,
                timestamp: userData.timestamp
            });
            localStorage.setItem('quizParticipants', JSON.stringify(allParticipants));
        }

        function showAdminPage() {
            loadAdminTable();
            showPage('adminPage');
        }

        function loadAdminTable() {
            const tableBody = document.getElementById('tableBody');
            tableBody.innerHTML = '';
            allParticipants.forEach(participant => {
                const row = tableBody.insertRow();
                row.innerHTML = `
                    <td>${participant.username}</td>
                    <td>${participant.bfStatus}</td>
                    <td>${participant.score}</td>
                    <td><span class="status-badge ${participant.result === 'WINNER' ? 'status-winner' : 'status-eliminated'}">${participant.result}</span></td>
                    <td>${participant.timestamp}</td>
                `;
            });
            if (allParticipants.length === 0) {
                tableBody.innerHTML = '<tr><td colspan="5" style="text-align: center; color: #999;">No participants yet</td></tr>';
            }
            document.getElementById('adminContent').classList.add('show');
        }

        function createMoneyRain() {
            const container = document.getElementById('moneyRain');
            for (let i = 0; i < 15; i++) {
                const money = document.createElement('div');
                money.className = 'money';
                money.textContent = '💰';
                money.style.left = Math.random() * 100 + '%';
                money.style.animationDelay = Math.random() * 1 + 's';
                container.appendChild(money);
                setTimeout(() => money.remove(), 5000);
            }
        }

        function createFlowerRain() {
            const container = document.getElementById('flowerRain');
            for (let i = 0; i < 12; i++) {
                const flower = document.createElement('div');
                flower.className = 'flower';
                flower.textContent = '🌸';
                flower.style.left = Math.random() * 100 + '%';
                flower.style.animationDelay = Math.random() * 1.5 + 's';
                container.appendChild(flower);
                setTimeout(() => flower.remove(), 6000);
            }
        }

        function createStars() {
            const container = document.getElementById('starsContainer');
            for (let i = 0; i < 20; i++) {
                const star = document.createElement('div');
                star.className = 'star';
                star.textContent = '⭐';
                star.style.left = Math.random() * 100 + '%';
                star.style.animationDelay = Math.random() * 1 + 's';
                container.appendChild(star);
                setTimeout(() => star.remove(), 4000);
            }
        }

        function showPage(pageId) {
            document.querySelectorAll('.container, #page1, #page4').forEach(page => {
                page.classList.remove('active');
                if (page.id === 'page1') page.style.display = 'none';
            });
            const page = document.getElementById(pageId);
            if (pageId === 'page1') {
                page.style.display = 'flex';
            } else {
                page.classList.add('active');
            }
        }

        function goToLoginPage() {
            document.getElementById('page1').style.display = 'flex';
            document.querySelectorAll('.container, #page4').forEach(page => page.classList.remove('active'));
            document.getElementById('userName').value = '';
            document.getElementById('userPassword').value = '';
        }
    </script>
</body>
</html>
