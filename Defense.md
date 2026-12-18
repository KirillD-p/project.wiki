# Защита проекта «Трекер COVID-19 (COVID-19 Tracker)»

[← Вернуться к Home](https://github.com/KirillD-p/project/wiki)

## 1. Презентация проекта
* **Файл презентации (PDF в репозитории):** [docs/slides.pdf](https://github.com/KirillD-p/project/blob/main/docs/slides.pdf)
* **Сайт пользовательской документации (GitHub Pages):** [https://github.io](https://kirilld-p.github.io/project/)

---

## 2. Краткое описание проекта и ключевые итоги

**«Трекер COVID-19 (COVID-19 Tracker)»** — информационно-аналитический веб-дашборд для мониторинга эпидемиологической статистики по 187 странам мира, аудита качества данных и краткосрочного прогнозирования суточного прироста заболеваемости (`New cases`).

### Ключевые результаты по этапам проекта (Лабораторные 1–8):
1. **Концепция и требования:** определены цели, границы продукта, стейкхолдеры ([Concept](https://github.com/KirillD-p/project/wiki/Concept), [Stakeholders](https://github.com/KirillD-p/project/wiki/Stakeholders)), 12 пользовательских сценариев ([Requirements](https://github.com/KirillD-p/project/wiki/Requirements)) и 8 измеримых нефункциональных требований ([Non-functional-requirements](https://github.com/KirillD-p/project/wiki/Non‐functional‐requirements)).
2. **Процесс и архитектура:** внедрена гибридная методология **Scrumban**, распределены роли по матрице RACI ([Team](https://github.com/KirillD-p/project/wiki/Team)), описана HLD-архитектура в PlantUML ([Architecture](https://github.com/KirillD-p/project/wiki/Architecture)) и настроена автоматизация Kanban-доски ([Development](https://github.com/KirillD-p/project/wiki/Development)).
3. **Декомпозиция, расписание и бюджет:** сформирована 3-уровневая структура [WBS](https://github.com/KirillD-p/project/wiki/WBS-(Work-Breakdown-Structure)) (10 задач в Issues), выполнена оценка трудозатрат по **Planning Poker** и **PERT** (`90,0 чел.-ч`), рассчитан критический путь (`9 рабочих дней`, [Estimation](https://github.com/KirillD-p/project/wiki/Estimation)) и бюджет методом «снизу-вверх» с анализом **EVM** (`BAC = 181 790 руб.`, [Budget](https://github.com/KirillD-p/project/wiki/Budget)).
4. **Аналитическое ядро и документация:** при хронологической валидации лучшей моделью стала **Ridge Regression** ($R^2 = 0,9713$, снижение `RMSE` на `14,4%` относительно Baseline); пользовательская документация развёрнута через **GitHub Actions** на **GitHub Pages** ([Pages](https://github.com/KirillD-p/project/wiki/Pages)).
