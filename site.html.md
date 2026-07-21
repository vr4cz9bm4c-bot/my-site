  
```
<!DOCTYPE html>
<html lang="ru">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>AUREUS EXCHANGE — Быстрый выкуп криптовалюты</title>
    
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Cinzel:wght@600;700;800&family=Inter:wght@300;400;500;600;700&display=swap" rel="stylesheet">

    <style>
        :root {
            --bg-dark: #070504;
            --bg-card: rgba(18, 13, 10, 0.85);
            --bg-card-hover: rgba(28, 20, 15, 0.95);
            --orange-main: #ff6a00;
            --orange-glow: rgba(255, 106, 0, 0.35);
            --gold-accent: #ffb700;
            --text-primary: #f5f0eb;
            --text-secondary: #9c8e85;
            --border-line: rgba(255, 106, 0, 0.18);
            --border-highlight: rgba(255, 106, 0, 0.45);
            
            --font-title: 'Cinzel', serif;
            --font-body: 'Inter', sans-serif;
        }

        * {
            box-sizing: border-box;
            margin: 0;
            padding: 0;
            scroll-behavior: smooth;
        }

        body {
            background-color: var(--bg-dark);
            color: var(--text-primary);
            font-family: var(--font-body);
            line-height: 1.6;
            overflow-x: hidden;
            position: relative;
        }

        /* Фоновое свечение */
        .bg-glow-layer {
            position: fixed;
            top: 0; left: 0; width: 100vw; height: 100vh;
            background-image: url('image_d76a10.jpg');
            background-size: cover;
            background-position: center;
            opacity: 0.18;
            filter: blur(8px);
            z-index: -2;
            pointer-events: none;
        }

        /* Парящие крипто-значки */
        .crypto-particles {
            position: fixed;
            top: 0; left: 0; width: 100%; height: 100%;
            z-index: -1;
            pointer-events: none;
            overflow: hidden;
        }

        .crypto-icon {
            position: absolute;
            font-family: var(--font-title);
            font-weight: 700;
            color: rgba(255, 106, 0, 0.12);
            border: 1px solid rgba(255, 106, 0, 0.12);
            padding: 8px 16px;
            border-radius: 30px;
            font-size: 13px;
            letter-spacing: 2px;
            animation: float 14s infinite ease-in-out;
            user-select: none;
            background: rgba(0,0,0,0.2);
        }

        @keyframes float {
            0%, 100% { transform: translateY(0) rotate(0deg); }
            50% { transform: translateY(-25px) rotate(4deg); }
        }

        h1, h2, h3, h4 {
            font-family: var(--font-title);
            letter-spacing: 1px;
            color: #ffffff;
        }

        .text-gradient {
            background: linear-gradient(135deg, #ffffff 20%, var(--orange-main) 80%, var(--gold-accent) 100%);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
        }

        /* Шапка */
        .header {
            position: fixed;
            top: 0; left: 0; width: 100%;
            padding: 20px 50px;
            display: flex;
            justify-content: space-between;
            align-items: center;
            background: rgba(7, 5, 4, 0.9);
            backdrop-filter: blur(15px);
            border-bottom: 1px solid var(--border-line);
            z-index: 1000;
        }

        .logo {
            font-family: var(--font-title);
            font-size: 22px;
            font-weight: 800;
            letter-spacing: 3px;
            color: #fff;
        }

        .logo span { color: var(--orange-main); }

        .nav-links {
            display: flex;
            gap: 35px;
        }

        .nav-links a {
            color: var(--text-secondary);
            text-decoration: none;
            font-size: 12px;
            font-weight: 600;
            text-transform: uppercase;
            letter-spacing: 1.5px;
            transition: 0.3s;
        }

        .nav-links a:hover { color: var(--orange-main); }

        .btn-header {
            background: linear-gradient(135deg, var(--orange-main), var(--gold-accent));
            color: #000;
            padding: 10px 24px;
            border-radius: 6px;
            font-weight: 700;
            font-size: 12px;
            text-transform: uppercase;
            letter-spacing: 1px;
            cursor: pointer;
            border: none;
            transition: 0.3s;
        }

        .btn-header:hover {
            box-shadow: 0 0 20px var(--orange-glow);
            transform: translateY(-2px);
        }

        /* Hero */
        .hero {
            padding: 180px 20px 90px 20px;
            text-align: center;
            max-width: 1050px;
            margin: 0 auto;
        }

        .hero-badge {
            display: inline-flex;
            align-items: center;
            gap: 8px;
            background: rgba(255, 106, 0, 0.08);
            border: 1px solid var(--border-line);
            padding: 8px 22px;
            border-radius: 30px;
            font-size: 11px;
            font-weight: 600;
            color: var(--orange-main);
            letter-spacing: 2px;
            text-transform: uppercase;
            margin-bottom: 30px;
        }

        .hero h1 {
            font-size: 56px;
            line-height: 1.15;
            margin-bottom: 25px;
        }

        .hero p {
            font-size: 17px;
            color: var(--text-secondary);
            max-width: 750px;
            margin: 0 auto 45px auto;
            font-weight: 300;
        }

        .cta-group {
            display: flex;
            justify-content: center;
            gap: 20px;
            flex-wrap: wrap;
            margin-bottom: 70px;
        }

        .btn-primary {
            background: linear-gradient(135deg, var(--orange-main), #d45500);
            color: #fff;
            padding: 18px 42px;
            border-radius: 6px;
            font-weight: 700;
            font-size: 13px;
            text-transform: uppercase;
            letter-spacing: 2px;
            text-decoration: none;
            box-shadow: 0 10px 30px rgba(255, 106, 0, 0.3);
            transition: 0.3s;
            display: inline-block;
            cursor: pointer;
            border: none;
        }

        .btn-primary:hover {
            transform: translateY(-3px);
            box-shadow: 0 15px 40px rgba(255, 106, 0, 0.5);
        }

        .btn-secondary {
            background: rgba(255, 255, 255, 0.03);
            border: 1px solid var(--border-line);
            color: var(--text-primary);
            padding: 18px 42px;
            border-radius: 6px;
            font-weight: 600;
            font-size: 13px;
            text-transform: uppercase;
            letter-spacing: 2px;
            text-decoration: none;
            transition: 0.3s;
            display: inline-block;
        }

        .btn-secondary:hover {
            border-color: var(--orange-main);
            color: var(--orange-main);
            background: rgba(255, 106, 0, 0.05);
        }

        /* Статистика */
        .stats-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
            gap: 25px;
            background: var(--bg-card);
            border: 1px solid var(--border-line);
            border-radius: 12px;
            padding: 35px;
            backdrop-filter: blur(10px);
        }

        .stat-card h3 {
            font-size: 38px;
            color: var(--orange-main);
        }

        .stat-card p {
            font-size: 12px;
            color: var(--text-secondary);
            text-transform: uppercase;
            letter-spacing: 1px;
            margin-top: 5px;
        }

        /* Секции */
        .section {
            padding: 90px 20px;
            max-width: 1200px;
            margin: 0 auto;
        }

        .section-header {
            text-align: center;
            margin-bottom: 60px;
        }

        .section-header h2 {
            font-size: 40px;
            margin-bottom: 15px;
        }

        .section-header p {
            color: var(--text-secondary);
            font-size: 15px;
            max-width: 650px;
            margin: 0 auto;
        }

        /* Как проходит обмен */
        .steps-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
            gap: 25px;
        }

        .step-card {
            background: var(--bg-card);
            border: 1px solid var(--border-line);
            padding: 35px;
            border-radius: 12px;
        }

        .step-num {
            font-family: var(--font-title);
            font-size: 36px;
            color: var(--orange-main);
            opacity: 0.5;
            margin-bottom: 10px;
        }

        .step-card h4 {
            font-size: 20px;
            margin-bottom: 10px;
        }

        .step-card p {
            color: var(--text-secondary);
            font-size: 14px;
        }

        /* Реестр */
        .registry-wrapper {
            background: rgba(15, 10, 8, 0.9);
            border: 1px solid var(--border-highlight);
            border-radius: 16px;
            padding: 45px;
            box-shadow: 0 20px 50px rgba(0,0,0,0.6);
            position: relative;
            overflow: hidden;
        }

        .registry-wrapper::before {
            content: '';
            position: absolute;
            top: 0; left: 0; width: 100%; height: 2px;
            background: linear-gradient(90deg, transparent, var(--orange-main), var(--gold-accent), transparent);
        }

        .registry-header-bar {
            display: flex;
            justify-content: space-between;
            align-items: center;
            border-bottom: 1px solid var(--border-line);
            padding-bottom: 25px;
            margin-bottom: 30px;
            flex-wrap: wrap;
            gap: 15px;
        }

        .registry-title-group {
            display: flex;
            align-items: center;
            gap: 12px;
        }

        .pulse-indicator {
            width: 10px;
            height: 10px;
            background-color: #2ed573;
            border-radius: 50%;
            box-shadow: 0 0 10px #2ed573;
        }

        .live-tag {
            background: rgba(46, 213, 115, 0.1);
            border: 1px solid rgba(46, 213, 115, 0.3);
            color: #2ed573;
            font-size: 11px;
            font-weight: 700;
            padding: 4px 12px;
            border-radius: 20px;
            letter-spacing: 1px;
            text-transform: uppercase;
        }

        .mock-transactions {
            display: flex;
            flex-direction: column;
            gap: 12px;
            margin-bottom: 35px;
        }

        .tx-row {
            display: flex;
            justify-content: space-between;
            align-items: center;
            background: rgba(255, 255, 255, 0.02);
            border: 1px solid rgba(255, 106, 0, 0.08);
            padding: 14px 20px;
            border-radius: 8px;
            font-size: 13px;
        }

        .tx-asset { font-weight: 700; color: #fff; }
        .tx-status { color: #2ed573; font-weight: 600; }
        .tx-hash { color: var(--text-secondary); font-family: monospace; }

        /* МОДАЛЬНОЕ ОКНО */
        .modal-overlay {
            position: fixed;
            top: 0; left: 0; width: 100vw; height: 100vh;
            background: rgba(0, 0, 0, 0.88);
            backdrop-filter: blur(12px);
            display: flex;
            justify-content: center;
            align-items: center;
            z-index: 2000;
            opacity: 0;
            pointer-events: none;
            transition: 0.3s opacity ease;
        }

        .modal-overlay.active {
            opacity: 1;
            pointer-events: all;
        }

        .modal-card {
            background: #0f0a07;
            border: 1px solid var(--border-highlight);
            border-radius: 16px;
            padding: 40px;
            width: 100%;
            max-width: 480px;
            position: relative;
            box-shadow: 0 20px 50px rgba(255, 106, 0, 0.15);
            transform: translateY(20px);
            transition: 0.3s transform ease;
        }

        .modal-overlay.active .modal-card {
            transform: translateY(0);
        }

        .modal-close {
            position: absolute;
            top: 20px; right: 20px;
            background: transparent;
            border: none;
            color: var(--text-secondary);
            font-size: 24px;
            cursor: pointer;
        }

        .form-group {
            margin-bottom: 20px;
            text-align: left;
        }

        .form-group label {
            display: block;
            font-size: 12px;
            color: var(--text-secondary);
            text-transform: uppercase;
            letter-spacing: 1px;
            margin-bottom: 8px;
            font-weight: 600;
        }

        .form-control {
            width: 100%;
            background: rgba(255, 255, 255, 0.04);
            border: 1px solid var(--border-line);
            border-radius: 8px;
            padding: 14px 16px;
            color: #fff;
            font-family: var(--font-body);
            font-size: 14px;
            outline: none;
        }

        .form-control:focus {
            border-color: var(--orange-main);
            background: rgba(255, 106, 0, 0.05);
        }

        select.form-control option {
            background: #0f0a07;
            color: #fff;
        }

        /* Контакты */
        .contacts-section {
            background: rgba(4, 3, 2, 0.98);
            border-top: 1px solid var(--border-line);
            padding: 90px 20px 40px 20px;
            text-align: center;
        }

        .contact-cards {
            display: flex;
            justify-content: center;
            gap: 25px;
            flex-wrap: wrap;
            margin-top: 40px;
        }

        .contact-card {
            background: var(--bg-card);
            border: 1px solid var(--border-line);
            padding: 35px;
            border-radius: 12px;
            min-width: 280px;
            flex: 1;
            max-width: 350px;
        }

        .contact-card a {
            color: #fff;
            text-decoration: none;
            font-weight: 700;
            font-size: 18px;
        }

        .contact-card a:hover { color: var(--orange-main); }

        .footer-text {
            color: rgba(156, 142, 133, 0.3);
            font-size: 12px;
            margin-top: 60px;
            border-top: 1px solid rgba(255,255,255,0.05);
            padding-top: 20px;
        }

        @media (max-width: 768px) {
            .header { padding: 15px 20px; }
            .nav-links { display: none; }
            .hero h1 { font-size: 34px; }
            .tx-hash { display: none; }
        }
    </style>
</head>
<body>

    <div class="bg-glow-layer"></div>

    <div class="crypto-particles">
        <div class="crypto-icon" style="top: 12%; left: 6%;">BTC / ₿</div>
        <div class="crypto-icon" style="top: 25%; right: 8%; animation-delay: -3s;">USDT / ₮</div>
        <div class="crypto-icon" style="top: 48%; left: 4%; animation-delay: -6s;">TON / 💎</div>
        <div class="crypto-icon" style="top: 65%; right: 10%; animation-delay: -2s;">TRX / ⚡</div>
        <div class="crypto-icon" style="top: 82%; left: 12%; animation-delay: -8s;">SOL / ☀️</div>
    </div>

    <!-- Шапка -->
    <header class="header">
        <div class="logo">AUREUS <span>EXCHANGE</span></div>
        <nav class="nav-links">
            <a href="#process">Процесс</a>
            <a href="#reports">Публичный Реестр</a>
            <a href="#contacts">Контакты</a>
        </nav>
        <button class="btn-header" onclick="openModal()">Создать заявку</button>
    </header>

    <!-- Главный экран -->
    <section class="hero">
        <div class="hero-badge">⚡️ МГНОВЕННЫЙ И ПРОЗРАЧНЫЙ ВЫКУП КРИПТОВАЛЮТЫ</div>
        <h1>Быстрый выкуп <br><span class="text-gradient">TRX | TON | SOL | USDT</span></h1>
        <p>Мы выплачиваем средства за 2–7 минут с обязательной фиксацией в открытом реестре. Максимальная скорость и никаких скрытых комиссий.</p>

        <div class="cta-group">
            <button class="btn-primary" onclick="openModal()">💬 Оформить заявку на сайте</button>
            <a href="https://t.me/tonfartrich" target="_blank" class="btn-secondary">📢 Telegram-канал</a>
        </div>

        <div class="stats-grid">
            <div class="stat-card">
                <h3>900+</h3>
                <p>Проведенных сделок</p>
            </div>
            <div class="stat-card">
                <h3>~5 мин</h3>
                <p>Средняя скорость выплаты</p>
            </div>
            <div class="stat-card">
                <h3>100%</h3>
                <p>Открытый реестр</p>
            </div>
        </div>
    </section>

    <!-- Процесс -->
    <section class="section" id="process">
        <div class="section-header">
            <h2>Как проходит обмен</h2>
            <p>Три шага до получения выплаты</p>
        </div>

        <div class="steps-grid">
            <div class="step-card">
                <div class="step-num">01</div>
                <h4>Заявка на сайте</h4>
                <p>Вы заполняете форму на сайте или пишете напрямую оператору <strong style="color:#fff;">@exchangetrxsol</strong>.</p>
            </div>
            <div class="step-card">
                <div class="step-num">02</div>
                <h4>Перевод актива</h4>
                <p>Отправляете криптовалюту на наш адрес в сетях TRON, TON, Solana или Ethereum.</p>
            </div>
            <div class="step-card">
                <div class="step-num">03</div>
                <h4>Выплата & Чек</h4>
                <p>Оператор мгновенно переводит вам средства и вносит запись о сделке в наш реестр.</p>
            </div>
        </div>
    </section>

    <!-- Реестр -->
    <section class="section" id="reports">
        <div class="registry-wrapper">
            <div class="registry-header-bar">
                <div class="registry-title-group">
                    <div class="pulse-indicator"></div>
                    <h3>Публичный реестр сделок</h3>
                </div>
                <span class="live-tag">Обновляется в реальном времени</span>
            </div>

            <p style="color: var(--text-secondary); margin-bottom: 25px; font-size: 14px;">
                Мы открыто фиксируем все проведенные выплаты в Google Таблице. Вы всегда можете проверить отчётность и убедиться в нашей надёжности.
            </p>

            <div class="mock-transactions">
                <div class="tx-row">
                    <div><span class="tx-asset">TRX → ВЫПЛАЧЕНО</span></div>
                    <div class="tx-hash">TXID: 8f92a...c41e</div>
                    <div class="tx-status">Успешно • 5 мин назад</div>
                </div>
                <div class="tx-row">
                    <div><span class="tx-asset">TON → ВЫПЛАЧЕНО</span></div>
                    <div class="tx-hash">TXID: e109b...9a0b</div>
                    <div class="tx-status">Успешно • 12 мин назад</div>
                </div>
                <div class="tx-row">
                    <div><span class="tx-asset">SOL → ВЫПЛАЧЕНО</span></div>
                    <div class="tx-hash">TXID: 3b71f...882d</div>
                    <div class="tx-status">Успешно • 24 мин назад</div>
                </div>
            </div>

            <div style="text-align: center;">
                <a href="https://docs.google.com/spreadsheets/d/e/2PACX-1vREFTALvdkYYyx8_wrIQ0F1a4X_ZX6f6aWTeqYCIH8q6V0Q9PqvYbWg5xk0u_ywIy4lrsYJnm5Zgo3c/pubhtml" target="_blank" class="btn-primary">
                    📊 Открыть полную таблицу отчетов ↗
                </a>
            </div>
        </div>
    </section>

    <!-- МОДАЛЬНОЕ ОКНО ЗАЯВКИ -->
    <div class="modal-overlay" id="orderModal">
        <div class="modal-card">
            <button class="modal-close" onclick="closeModal()">✕</button>
            <h3>Заявка на обмен</h3>
            <p>Укажите детали обмена для оперативной обработки</p>

            <form id="exchangeForm" onsubmit="sendOrder(event)">
                <div class="form-group">
                    <label>Выберите криптовалюту</label>
                    <select class="form-control" id="assetSelect" required>
                        <option value="TRX (Tron)">TRX (Tron)</option>
                        <option value="TON (Toncoin)">TON (Toncoin)</option>
                        <option value="SOL (Solana)">SOL (Solana)</option>
                        <option value="USDT (Tether)">USDT (Tether)</option>
                    </select>
                </div>

                <div class="form-group">
                    <label>Сумма обмена</label>
                    <input type="text" class="form-control" id="amountInput" placeholder="Например: 500 TRX или 100 USDT" required>
                </div>

                <div class="form-group">
                    <label>Ваш Telegram (@username)</label>
                    <input type="text" class="form-control" id="tgInput" placeholder="@username" required>
                </div>

                <button type="submit" class="btn-primary" style="width: 100%; margin-top: 10px;">⚡️ Отправить заявку оператору</button>
            </form>
        </div>
    </div>

    <!-- Контакты -->
    <section class="contacts-section" id="contacts">
        <h2>Готовы провести обмен?</h2>
        <p style="color: var(--text-secondary); margin-top: 10px;">Свяжитесь с оператором напрямую</p>

        <div class="contact-cards">
            <div class="contact-card">
                <h5 style="color: var(--text-secondary); font-size: 11px; text-transform: uppercase; letter-spacing: 2px; margin-bottom: 10px;">Персональный оператор</h5>
                <a href="https://t.me/exchangetrxsol" target="_blank">@exchangetrxsol</a>
            </div>
            <div class="contact-card">
                <h5 style="color: var(--text-secondary); font-size: 11px; text-transform: uppercase; letter-spacing: 2px; margin-bottom: 10px;">Официальный Канал</h5>
                <a href="https://t.me/tonfartrich" target="_blank">@tonfartrich</a>
            </div>
        </div>

        <div class="footer-text">
            © 2026 AUREUS EXCHANGE. Все права защищены.
        </div>
    </section>

    <!-- Скрипты -->
    <script>
        function openModal() {
            document.getElementById('orderModal').classList.add('active');
        }

        function closeModal() {
            document.getElementById('orderModal').classList.remove('active');
        }

        window.onclick = function(event) {
            const modal = document.getElementById('orderModal');
            if (event.target === modal) closeModal();
        }

        function sendOrder(event) {
            event.preventDefault();
            const asset = document.getElementById('assetSelect').value;
            const amount = document.getElementById('amountInput').value;
            const tg = document.getElementById('tgInput').value;

            const text = `Здравствуйте! Хочу оформить обмен на сайте:%0A%0A• Монета: ${asset}%0A• Сумма: ${amount}%0A• Мой контакт: ${tg}`;
            window.open(`https://t.me/exchangetrxsol?text=${text}`, '_blank');
            closeModal();
        }
    </script>

</body>
</html>

```
