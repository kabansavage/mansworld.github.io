<!DOCTYPE html>
<html lang="ru">
<head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>Раздел «Достижения» / интерфейс брокера</title>
    <link rel="preconnect" href="https://fonts.googleapis.com" />
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
    <link href="https://fonts.googleapis.com/css2?family=Onest:wght@400;500;600;700&display=swap" rel="stylesheet" />
    <style>
        * { margin: 0; padding: 0; box-sizing: border-box; }
        body {
            font-family: 'Onest', system-ui, -apple-system, sans-serif;
            background: #F5F6F5;
            color: #171717;
            min-height: 100vh;
            display: flex;
            align-items: center;
            justify-content: center;
            padding: 24px;
        }

        .card {
            max-width: 1200px;
            width: 100%;
            background: rgba(255,255,255,.6);
            backdrop-filter: blur(18px) saturate(1.4);
            -webkit-backdrop-filter: blur(18px) saturate(1.4);
            border-radius: 36px;
            border: 1px solid rgba(255,255,255,.75);
            box-shadow: 0 30px 70px -34px rgba(30,45,90,.28), inset 0 1px 0 rgba(255,255,255,.7);
            padding: 28px 32px 32px;
        }

        .head {
            display: flex;
            flex-wrap: wrap;
            align-items: center;
            justify-content: space-between;
            gap: 16px 24px;
            margin-bottom: 28px;
        }
        .head h1 {
            font-weight: 700;
            font-size: 26px;
            letter-spacing: -.02em;
            display: flex;
            align-items: center;
            gap: 12px;
        }
        .head h1 small {
            font-size: 14px;
            font-weight: 500;
            background: #2653C3;
            color: #fff;
            padding: 2px 14px;
            border-radius: 40px;
            letter-spacing: .01em;
        }
        .stats {
            display: flex;
            gap: 24px;
            font-size: 14px;
            color: #7d8582;
            font-weight: 500;
            flex-wrap: wrap;
            align-items: center;
        }
        .stats span { color: #171717; font-weight: 700; }

        .profile {
            display: flex;
            align-items: center;
            gap: 20px;
            background: #fff;
            padding: 6px 20px 6px 16px;
            border-radius: 60px;
            box-shadow: 0 4px 12px rgba(0,0,0,.04);
            border: 1px solid rgba(255,255,255,.5);
        }
        .profile .points {
            display: flex;
            align-items: center;
            gap: 6px;
            font-weight: 600;
            font-size: 15px;
        }
        .profile .points .coin-svg {
            width: 22px;
            height: 22px;
            display: inline-block;
            flex-shrink: 0;
        }
        .profile .points .num { color: #2653C3; font-size: 18px; }
        .profile .rank {
            display: flex;
            align-items: center;
            gap: 6px;
            font-size: 14px;
            color: #4a5068;
            font-weight: 500;
        }
        .profile .rank .rank-icon { font-size: 16px; }
        .profile .rank .name { color: #171717; font-weight: 700; }
        .profile .divider { width: 1px; height: 28px; background: #eef0f4; }

        .banner {
            background: #eef3f8;
            border-radius: 20px;
            padding: 16px 24px;
            margin-bottom: 28px;
            display: none;
            align-items: center;
            justify-content: space-between;
            flex-wrap: wrap;
            gap: 16px;
            border-left: 5px solid #2653C3;
            box-shadow: 0 8px 20px -12px rgba(38,83,195,.2);
        }
        .banner.show { display: flex; }
        .banner-left {
            display: flex;
            align-items: center;
            gap: 16px;
        }
        .banner-icon {
            font-size: 28px;
            background: #fff;
            width: 48px;
            height: 48px;
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            box-shadow: 0 4px 12px rgba(0,0,0,.04);
        }
        .banner-text h4 { font-weight: 700; font-size: 17px; }
        .banner-text p { font-size: 14px; color: #4a5068; margin-top: 2px; }
        .banner-text .level-tag {
            display: inline-block;
            background: #2653C3;
            color: #fff;
            font-size: 11px;
            font-weight: 600;
            padding: 2px 14px;
            border-radius: 40px;
            margin-top: 4px;
        }
        .banner-btn {
            background: #2653C3;
            border: none;
            color: #fff;
            padding: 10px 28px;
            border-radius: 40px;
            font-weight: 600;
            font-size: 14px;
            cursor: pointer;
            transition: background .2s, transform .15s;
            white-space: nowrap;
        }
        .banner-btn:hover { background: #1a40a0; transform: scale(1.02); }

        .tabs {
            display: flex;
            gap: 6px;
            flex-wrap: wrap;
            margin-bottom: 20px;
            border-bottom: 1px solid #eef0f4;
            padding-bottom: 14px;
        }
        .tab-btn {
            background: transparent;
            border: none;
            padding: 8px 20px;
            border-radius: 40px;
            font-size: 14px;
            font-weight: 500;
            color: #4a5068;
            cursor: pointer;
            transition: .2s;
            display: flex;
            align-items: center;
            gap: 6px;
        }
        .tab-btn:hover { background: #f0f4ff; color: #171717; }
        .tab-btn.active { background: #2653C3; color: #fff; }
        .tab-btn .tab-icon { font-size: 16px; }
        .tab-btn .tab-count { font-size: 12px; opacity: .7; font-weight: 400; }
        .tab-btn.active .tab-count { opacity: 1; }

        .filters {
            display: flex;
            gap: 8px;
            flex-wrap: wrap;
            margin-bottom: 24px;
            padding-bottom: 4px;
        }
        .filter-btn {
            background: transparent;
            border: none;
            padding: 6px 16px;
            border-radius: 40px;
            font-size: 13px;
            font-weight: 500;
            color: #4a5068;
            cursor: pointer;
            transition: .2s;
        }
        .filter-btn:hover { background: #f0f4ff; color: #171717; }
        .filter-btn.active { background: #2653C3; color: #fff; }

        .grid {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(240px, 1fr));
            gap: 20px;
        }
        .achievement {
            background: #fff;
            border: 1px solid #eef0f4;
            border-radius: 20px;
            padding: 20px 18px 18px;
            transition: box-shadow .2s, transform .15s;
            display: flex;
            flex-direction: column;
            position: relative;
        }
        .achievement:hover {
            box-shadow: 0 12px 28px -12px rgba(0,0,0,.08);
            transform: translateY(-3px);
        }
        .achievement.locked { opacity: .6; filter: grayscale(.3); }
        .achievement.legendary {
            border-color: #F5C842;
            background: linear-gradient(135deg, #fffdf5, #fff8e7);
        }
        .achievement.legendary .ach-level { background: #F5C842; color: #7a5a0a; }
        .achievement.legendary .ach-reward { background: #fff5d6; border-color: #f0d080; }
        .legendary-badge {
            position: absolute;
            top: -6px;
            right: -6px;
            background: #F5C842;
            color: #7a5a0a;
            font-size: 10px;
            font-weight: 700;
            padding: 2px 12px;
            border-radius: 40px;
            text-transform: uppercase;
            letter-spacing: .04em;
            box-shadow: 0 2px 8px rgba(245,200,66,.4);
        }

        .ach-reward {
            display: flex;
            align-items: center;
            gap: 12px;
            background: #f8f9fc;
            border-radius: 12px;
            padding: 8px 12px;
            margin-top: 10px;
            font-size: 13px;
            border: 1px solid #eef0f4;
            flex-wrap: wrap;
        }
        .ach-reward .reward-points {
            display: flex;
            align-items: center;
            gap: 4px;
            font-weight: 600;
            color: #2653C3;
        }
        .ach-reward .reward-points .coin-svg-sm {
            width: 16px;
            height: 16px;
            display: inline-block;
            flex-shrink: 0;
        }
        .ach-reward .reward-rank {
            display: flex;
            align-items: center;
            gap: 4px;
            color: #4a5068;
            font-weight: 500;
        }
        .ach-reward .reward-rank .rank-icon { font-size: 14px; }
        .ach-reward .reward-rank .rank-name { color: #171717; font-weight: 700; }

        .ach-top {
            display: flex;
            justify-content: space-between;
            align-items: flex-start;
            margin-bottom: 12px;
        }
        .ach-icon {
            font-size: 32px;
            background: #f8f9fc;
            width: 52px;
            height: 52px;
            border-radius: 14px;
            display: flex;
            align-items: center;
            justify-content: center;
        }
        .ach-status {
            font-size: 12px;
            font-weight: 600;
            padding: 4px 12px;
            border-radius: 40px;
        }
        .ach-status.done { background: #e3f5e9; color: #0f7b3a; }
        .ach-status.in-progress { background: #fff3d6; color: #b1650c; }
        .ach-status.locked { background: #f0f2f6; color: #6e7787; }

        .ach-title { font-weight: 700; font-size: 16px; margin-bottom: 4px; }
        .ach-desc { font-size: 14px; color: #4a5068; line-height: 1.4; flex: 1; }
        .ach-level {
            display: inline-block;
            background: #eef3ff;
            color: #2653C3;
            font-size: 12px;
            font-weight: 600;
            padding: 2px 14px;
            border-radius: 40px;
            margin: 12px 0 10px;
            align-self: flex-start;
        }
        .ach-progress { width: 100%; height: 6px; background: #eef0f4; border-radius: 10px; overflow: hidden; margin-top: 4px; }
        .ach-progress .bar { height: 100%; background: #2653C3; border-radius: 10px; transition: width .4s; }
        .ach-footer { display: flex; justify-content: space-between; font-size: 13px; color: #6e7787; margin-top: 10px; }

        .empty {
            grid-column: 1 / -1;
            text-align: center;
            padding: 48px 20px;
            color: #6e7787;
        }
        .empty .empty-icon { font-size: 40px; margin-bottom: 8px; }

        .sim-btn {
            background: #2653C3;
            color: #fff;
            border: none;
            padding: 8px 22px;
            border-radius: 40px;
            font-weight: 600;
            font-size: 14px;
            cursor: pointer;
            transition: .2s;
        }
        .sim-btn:hover { background: #1a40a0; transform: scale(1.02); }

        .coin-svg {
            width: 20px;
            height: 20px;
            display: inline-block;
            flex-shrink: 0;
        }

        @media (max-width: 600px) {
            .card { padding: 20px 16px; }
            .head { flex-direction: column; align-items: stretch; }
            .stats { justify-content: space-around; }
            .profile { padding: 6px 14px; flex-wrap: wrap; gap: 8px; }
            .grid { grid-template-columns: 1fr; }
            .banner { flex-direction: column; align-items: stretch; }
            .banner-btn { width: 100%; text-align: center; }
            .tabs { gap: 4px; }
            .tab-btn { padding: 6px 14px; font-size: 13px; }
        }
    </style>
</head>
<body>

<div class="card">
    <div class="head">
        <h1>🏆 Достижения <small>Новое</small></h1>
        <div class="stats">
            <div>✅ <span id="completedCount">0</span> / <span id="totalCount">0</span></div>
            <div>⭐ Уровней: <span id="levelsCount">0</span></div>

            <div class="profile">
                <div class="points">
                    <svg class="coin-svg" viewBox="0 0 100 100" fill="none" xmlns="http://www.w3.org/2000/svg">
                        <circle cx="50" cy="50" r="48" fill="#F5C842" stroke="#D4A020" stroke-width="3"/>
                        <circle cx="50" cy="50" r="38" fill="#FADB67" stroke="#E8B830" stroke-width="2"/>
                        <text x="50" y="58" font-family="Arial, sans-serif" font-size="32" font-weight="700" fill="#B8860B" text-anchor="middle">$</text>
                        <ellipse cx="38" cy="36" rx="12" ry="8" fill="#FFE58A" opacity="0.4" transform="rotate(-20, 38, 36)"/>
                    </svg>
                    <span class="num" id="userPoints">0</span>
                </div>
                <div class="divider"></div>
                <div class="rank">
                    <span class="rank-icon">🏅</span>
                    Звание: <span class="name" id="userRank">Новичок</span>
                </div>
            </div>

            <button class="sim-btn" id="simBtn">➕ Пройти курс</button>
        </div>
    </div>

    <div class="banner" id="banner">
        <div class="banner-left">
            <div class="banner-icon">🎉</div>
            <div class="banner-text">
                <h4 id="bannerTitle">Новое достижение!</h4>
                <p id="bannerDesc">Вы получили награду за прохождение курса</p>
                <span class="level-tag" id="bannerLevel">Уровень 1</span>
            </div>
        </div>
        <button class="banner-btn" id="bannerBtn">Подробнее</button>
    </div>

    <div class="tabs">
        <button class="tab-btn active" data-tab="all"><span class="tab-icon">📚</span> Все <span class="tab-count" id="tabAllCount">0</span></button>
        <button class="tab-btn" data-tab="learning"><span class="tab-icon">📖</span> Обучение <span class="tab-count" id="tabLearningCount">0</span></button>
        <button class="tab-btn" data-tab="events"><span class="tab-icon">🎪</span> Мероприятия <span class="tab-count" id="tabEventsCount">0</span></button>
        <button class="tab-btn" data-tab="legendary"><span class="tab-icon">⭐</span> Легендарные <span class="tab-count" id="tabLegendaryCount">0</span></button>
    </div>

    <div class="filters">
        <button class="filter-btn active" data-filter="all">Все</button>
        <button class="filter-btn" data-filter="done">✅ Выполненные</button>
        <button class="filter-btn" data-filter="in-progress">🔄 В процессе</button>
        <button class="filter-btn" data-filter="locked">🔒 Заблокированы</button>
    </div>

    <div class="grid" id="grid"></div>
</div>

<script>
    (function() {
        let userPoints = 0;
        let userRank = 'Новичок';

        // ----- ФУНКЦИЯ ДЛЯ СОЗДАНИЯ SVG МОНЕТКИ (HTML-элемент) -----
        function createCoinSVG(size) {
            const svg = document.createElementNS('http://www.w3.org/2000/svg', 'svg');
            svg.setAttribute('viewBox', '0 0 100 100');
            svg.setAttribute('width', size);
            svg.setAttribute('height', size);
            svg.style.display = 'inline-block';
            svg.style.flexShrink = '0';
            svg.style.verticalAlign = 'middle';

            const circle1 = document.createElementNS('http://www.w3.org/2000/svg', 'circle');
            circle1.setAttribute('cx', '50');
            circle1.setAttribute('cy', '50');
            circle1.setAttribute('r', '48');
            circle1.setAttribute('fill', '#F5C842');
            circle1.setAttribute('stroke', '#D4A020');
            circle1.setAttribute('stroke-width', '3');
            svg.appendChild(circle1);

            const circle2 = document.createElementNS('http://www.w3.org/2000/svg', 'circle');
            circle2.setAttribute('cx', '50');
            circle2.setAttribute('cy', '50');
            circle2.setAttribute('r', '38');
            circle2.setAttribute('fill', '#FADB67');
            circle2.setAttribute('stroke', '#E8B830');
            circle2.setAttribute('stroke-width', '2');
            svg.appendChild(circle2);

            const text = document.createElementNS('http://www.w3.org/2000/svg', 'text');
            text.setAttribute('x', '50');
            text.setAttribute('y', '58');
            text.setAttribute('font-family', 'Arial, sans-serif');
            text.setAttribute('font-size', '32');
            text.setAttribute('font-weight', '700');
            text.setAttribute('fill', '#B8860B');
            text.setAttribute('text-anchor', 'middle');
            text.textContent = '$';
            svg.appendChild(text);

            const ell = document.createElementNS('http://www.w3.org/2000/svg', 'ellipse');
            ell.setAttribute('cx', '38');
            ell.setAttribute('cy', '36');
            ell.setAttribute('rx', '12');
            ell.setAttribute('ry', '8');
            ell.setAttribute('fill', '#FFE58A');
            ell.setAttribute('opacity', '0.4');
            ell.setAttribute('transform', 'rotate(-20, 38, 36)');
            svg.appendChild(ell);

            return svg;
        }

        // ----- ФУНКЦИЯ ДЛЯ ВСТАВКИ МОНЕТКИ В ТЕКСТ (заменяет плейсхолдер) -----
        function injectCoinIntoText(text, size) {
            const temp = document.createElement('div');
            temp.innerHTML = text;
            // заменяем все вхождения {{coin}} на SVG
            const nodes = temp.childNodes;
            const fragment = document.createDocumentFragment();
            for (const node of nodes) {
                if (node.nodeType === 3) { // текстовый узел
                    const parts = node.textContent.split(/\{\{coin\}\}/);
                    for (let i = 0; i < parts.length; i++) {
                        if (i > 0) {
                            fragment.appendChild(createCoinSVG(size));
                        }
                        if (parts[i]) {
                            fragment.appendChild(document.createTextNode(parts[i]));
                        }
                    }
                } else {
                    fragment.appendChild(node.cloneNode(true));
                }
            }
            return fragment;
        }

        // ----- ДАННЫЕ -----
        const data = [
            { id: 1, title: 'Первый шаг', desc: 'Завершите первый модуль «Основы»', icon: '🚀', level: 1, maxLevel: 3, status: 'done', progress: 100, course: 'Основы', rewardPoints: 100, rewardRank: 'Новичок', tab: 'learning' },
            { id: 2, title: 'Знаток Python', desc: 'Сдайте все тесты на 90%+', icon: '🐍', level: 2, maxLevel: 3, status: 'in-progress', progress: 60, course: 'Python', rewardPoints: 200, rewardRank: 'Junior Developer', tab: 'learning' },
            { id: 3, title: 'Мастер вёрстки', desc: 'Создайте 3 макета в HTML/CSS', icon: '🎨', level: 1, maxLevel: 4, status: 'locked', progress: 0, course: 'Веб-дизайн', rewardPoints: 150, rewardRank: 'Вёрстальщик', tab: 'learning' },
            { id: 4, title: 'Аналитик данных', desc: 'Завершите курс «Аналитика»', icon: '📊', level: 3, maxLevel: 3, status: 'done', progress: 100, course: 'Аналитика', rewardPoints: 300, rewardRank: 'Аналитик', tab: 'learning' },
            { id: 5, title: 'Вебинар по трейдингу', desc: 'Посетите вебинар «Как начать торговать»', icon: '📹', level: 1, maxLevel: 2, status: 'done', progress: 100, course: 'Мероприятия', rewardPoints: 80, rewardRank: 'Слушатель', tab: 'events' },
            { id: 6, title: 'Интенсив по аналитике', desc: 'Пройдите 3-дневный интенсив', icon: '🔥', level: 2, maxLevel: 3, status: 'in-progress', progress: 45, course: 'Мероприятия', rewardPoints: 120, rewardRank: 'Интенсивник', tab: 'events' },
            { id: 7, title: 'Хакатон по финансам', desc: 'Участвуйте в командном хакатоне', icon: '💻', level: 1, maxLevel: 3, status: 'locked', progress: 0, course: 'Мероприятия', rewardPoints: 250, rewardRank: 'Хакатонщик', tab: 'events' },
            { id: 8, title: 'День рождения школы', desc: 'Примите участие в праздновании Дня рождения школы', icon: '🎂', level: 3, maxLevel: 3, status: 'done', progress: 100, course: 'Легендарное', rewardPoints: 500, rewardRank: 'Легенда школы', tab: 'legendary', legendary: true },
            { id: 9, title: 'Юбилейный курс', desc: 'Пройдите юбилейный 10-й курс школы', icon: '🏆', level: 2, maxLevel: 3, status: 'locked', progress: 0, course: 'Легендарное', rewardPoints: 1000, rewardRank: 'Юбиляр', tab: 'legendary', legendary: true },
            { id: 10, title: 'Наставник года', desc: 'Станьте лучшим наставником в рейтинге', icon: '👑', level: 3, maxLevel: 3, status: 'locked', progress: 0, course: 'Легендарное', rewardPoints: 800, rewardRank: 'Наставник года', tab: 'legendary', legendary: true }
        ];

        let achievements = data.map(a => ({ ...a, _bannerShown: false }));
        let currentTab = 'all';
        let currentFilter = 'all';

        const grid = document.getElementById('grid');
        const banner = document.getElementById('banner');
        const bannerTitle = document.getElementById('bannerTitle');
        const bannerDesc = document.getElementById('bannerDesc');
        const bannerLevel = document.getElementById('bannerLevel');
        const bannerBtn = document.getElementById('bannerBtn');
        const completedCount = document.getElementById('completedCount');
        const totalCount = document.getElementById('totalCount');
        const levelsCount = document.getElementById('levelsCount');
        const userPointsEl = document.getElementById('userPoints');
        const userRankEl = document.getElementById('userRank');
        const tabBtns = document.querySelectorAll('.tab-btn');
        const filterBtns = document.querySelectorAll('.filter-btn');
        const simBtn = document.getElementById('simBtn');
        const tabCounts = {
            all: document.getElementById('tabAllCount'),
            learning: document.getElementById('tabLearningCount'),
            events: document.getElementById('tabEventsCount'),
            legendary: document.getElementById('tabLegendaryCount')
        };

        function updateProfile() {
            userPointsEl.textContent = userPoints;
            userRankEl.textContent = userRank;
        }

        function updateStats() {
            const total = achievements.length;
            const done = achievements.filter(a => a.status === 'done').length;
            const levels = new Set(achievements.map(a => a.level)).size;
            completedCount.textContent = done;
            totalCount.textContent = total;
            levelsCount.textContent = levels;

            tabCounts.all.textContent = achievements.length;
            tabCounts.learning.textContent = achievements.filter(a => a.tab === 'learning').length;
            tabCounts.events.textContent = achievements.filter(a => a.tab === 'events').length;
            tabCounts.legendary.textContent = achievements.filter(a => a.tab === 'legendary').length;

            updateProfile();
        }

        function grantReward(ach) {
            if (!ach.rewardPoints && !ach.rewardRank) return;
            let msg = '';
            if (ach.rewardPoints) {
                userPoints += ach.rewardPoints;
                msg += `+${ach.rewardPoints} 🪙 `;
            }
            if (ach.rewardRank) {
                if (userRank === 'Новичок' || ach.rewardRank !== 'Новичок') {
                    userRank = ach.rewardRank;
                    msg += `🏅 "${ach.rewardRank}"`;
                }
            }
            updateProfile();
            if (msg) {
                // очищаем и вставляем с монеткой
                bannerDesc.innerHTML = '';
                const text = `🎁 Награда: ${msg}`;
                const parts = text.split('🪙');
                for (let i = 0; i < parts.length; i++) {
                    if (i > 0) {
                        bannerDesc.appendChild(createCoinSVG(16));
                    }
                    if (parts[i]) {
                        bannerDesc.appendChild(document.createTextNode(parts[i]));
                    }
                }
            }
        }

        function showBanner(ach) {
            if (!ach) return;
            bannerTitle.textContent = `🎉 ${ach.title}`;

            bannerDesc.innerHTML = '';
            let descText = ach.desc;
            if (ach.rewardPoints || ach.rewardRank) {
                let pts = ach.rewardPoints ? `+${ach.rewardPoints} 🪙` : '';
                let rnk = ach.rewardRank ? `🏅 ${ach.rewardRank}` : '';
                descText += ` (${pts}${pts && rnk ? ' ' : ''}${rnk})`;
            }
            // вставляем с монеткой
            const parts = descText.split('🪙');
            for (let i = 0; i < parts.length; i++) {
                if (i > 0) {
                    bannerDesc.appendChild(createCoinSVG(16));
                }
                if (parts[i]) {
                    bannerDesc.appendChild(document.createTextNode(parts[i]));
                }
            }

            bannerLevel.textContent = `Уровень ${ach.level} из ${ach.maxLevel}`;
            banner.classList.add('show');
            clearTimeout(window._bannerTimeout);
            window._bannerTimeout = setTimeout(() => banner.classList.remove('show'), 7000);
            bannerBtn.onclick = () => {
                const card = document.querySelector(`[data-id="${ach.id}"]`);
                if (card) {
                    card.scrollIntoView({ behavior: 'smooth', block: 'center' });
                    card.style.boxShadow = '0 0 0 3px #2653C3';
                    setTimeout(() => card.style.boxShadow = '', 1800);
                }
                banner.classList.remove('show');
            };
        }

        function render() {
            let filtered = achievements;
            if (currentTab !== 'all') filtered = filtered.filter(a => a.tab === currentTab);

            if (currentFilter === 'done') filtered = filtered.filter(a => a.status === 'done');
            else if (currentFilter === 'in-progress') filtered = filtered.filter(a => a.status === 'in-progress');
            else if (currentFilter === 'locked') filtered = filtered.filter(a => a.status === 'locked');

            if (filtered.length === 0) {
                grid.innerHTML = `<div class="empty"><div class="empty-icon">🔍</div><p>Нет достижений в этом разделе</p></div>`;
                updateStats();
                return;
            }

            let html = '';
            filtered.forEach(ach => {
                const lockedClass = ach.status === 'locked' ? 'locked' : '';
                const legendaryClass = ach.legendary ? 'legendary' : '';
                const statusMap = {
                    'done': { label: '✅ Выполнено', cls: 'done' },
                    'in-progress': { label: '🔄 В процессе', cls: 'in-progress' },
                    'locked': { label: '🔒 Заблокировано', cls: 'locked' }
                };
                const st = statusMap[ach.status] || { label: ach.status, cls: '' };
                const progressWidth = ach.progress || 0;

                const legendaryBadge = ach.legendary ? `<span class="legendary-badge">⭐ Легенда</span>` : '';

                // Формируем HTML для награды с монеткой через плейсхолдер {{coin}}
                let rewardHtml = '';
                if (ach.rewardPoints || ach.rewardRank) {
                    let pointsText = ach.rewardPoints ? `+${ach.rewardPoints} {{coin}}` : '';
                    let rankText = ach.rewardRank ? `🏅 ${ach.rewardRank}` : '';
                    let rewardText = pointsText + (pointsText && rankText ? ' · ' : '') + rankText;

                    rewardHtml = `
                        <div class="ach-reward" data-reward="${rewardText}">
                            <span class="reward-points">${ach.rewardPoints ? `+${ach.rewardPoints} <span class="coin-placeholder"></span>` : ''}</span>
                            ${ach.rewardPoints && ach.rewardRank ? '<span style="color:#d4ddda;font-size:18px;">·</span>' : ''}
                            <span class="reward-rank">${ach.rewardRank ? `<span class="rank-icon">🏅</span> <span class="rank-name">${ach.rewardRank}</span>` : ''}</span>
                        </div>
                    `;
                }

                html += `
                    <div class="achievement ${lockedClass} ${legendaryClass}" data-id="${ach.id}">
                        ${legendaryBadge}
                        <div class="ach-top">
                            <div class="ach-icon">${ach.icon}</div>
                            <span class="ach-status ${st.cls}">${st.label}</span>
                        </div>
                        <div class="ach-title">${ach.title}</div>
                        <div class="ach-desc">${ach.desc}</div>
                        <span class="ach-level">🏅 Уровень ${ach.level} / ${ach.maxLevel}</span>
                        ${rewardHtml}
                        <div class="ach-progress"><div class="bar" style="width:${progressWidth}%;"></div></div>
                        <div class="ach-footer"><span>${ach.course}</span><span>${progressWidth}%</span></div>
                    </div>
                `;
            });

            grid.innerHTML = html;

            // После вставки HTML — заменяем все .coin-placeholder на SVG
            document.querySelectorAll('.coin-placeholder').forEach(el => {
                const parent = el.parentNode;
                const coin = createCoinSVG(16);
                coin.style.marginLeft = '2px';
                parent.replaceChild(coin, el);
            });

            updateStats();

            const justDone = achievements.find(a => a.status === 'done' && !a._bannerShown);
            if (justDone) {
                justDone._bannerShown = true;
                grantReward(justDone);
                showBanner(justDone);
            }
        }

        // ----- вкладки -----
        tabBtns.forEach(btn => {
            btn.addEventListener('click', function() {
                tabBtns.forEach(b => b.classList.remove('active'));
                this.classList.add('active');
                currentTab = this.dataset.tab;
                render();
            });
        });

        // ----- фильтры -----
        filterBtns.forEach(btn => {
            btn.addEventListener('click', function() {
                filterBtns.forEach(b => b.classList.remove('active'));
                this.classList.add('active');
                currentFilter = this.dataset.filter;
                render();
            });
        });

        // ----- симуляция -----
        simBtn.addEventListener('click', function() {
            const newAch = {
                id: Date.now(),
                title: 'Фондовый рынок',
                desc: 'Вы успешно завершили курс по Фондовому рынку!',
                icon: '📈',
                level: 2,
                maxLevel: 3,
                status: 'done',
                progress: 100,
                course: 'Обучение',
                rewardPoints: 500,
                rewardRank: 'Начинающий трейдер',
                tab: 'learning',
                _bannerShown: false
            };
            achievements.push(newAch);
            render();
            banner.scrollIntoView({ behavior: 'smooth', block: 'center' });
        });

        // ----- двойной клик для теста -----
        grid.addEventListener('dblclick', function(e) {
            const card = e.target.closest('.achievement');
            if (!card) return;
            const id = parseInt(card.dataset.id);
            const ach = achievements.find(a => a.id === id);
            if (ach && ach.status === 'locked') {
                ach.status = 'done';
                ach.progress = 100;
                ach._bannerShown = false;
                render();
            }
        });

        // ----- инициализация -----
        function initBanner() {
            const firstDone = achievements.find(a => a.status === 'done');
            if (firstDone) {
                firstDone._bannerShown = true;
                grantReward(firstDone);
                setTimeout(() => showBanner(firstDone), 500);
            }
        }

        render();
        initBanner();
    })();
</script>
</body>
</html>
</html>
