<!DOCTYPE html>
<html lang="tg">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>B7.WEB | Бахтовар Сидиқзода — Сохтани Сайт ва Telegram-ботҳо</title>
    <style>
        :root {
            --bg-main: #09090b;
            --bg-card: #121216;
            --bg-card-hover: #18181f;
            --gold: #d4af37;
            --gold-bright: #f5d77f;
            --gold-dark: #997a15;
            --text-white: #ffffff;
            --text-gray: #a1a1aa;
            --border-color: #27272a;
        }
        * { box-sizing: border-box; margin: 0; padding: 0; font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif; scroll-behavior: smooth; }
        body { background-color: var(--bg-main); color: var(--text-white); line-height: 1.6; }
        .container { max-width: 1050px; margin: 0 auto; padding: 0 20px; }
        /* Navigation */
        nav { position: sticky; top: 0; background: rgba(9, 9, 11, 0.9); backdrop-filter: blur(10px); border-bottom: 1px solid var(--border-color); z-index: 100; padding: 15px 0; }
        .nav-inner { display: flex; justify-content: space-between; align-items: center; }
        .logo { font-size: 22px; font-weight: 800; letter-spacing: 2px; background: linear-gradient(90deg, var(--gold), var(--gold-bright)); -webkit-background-clip: text; -webkit-text-fill-color: transparent; }
        .nav-links { display: flex; gap: 20px; }
        .nav-links a { color: var(--text-gray); text-decoration: none; font-size: 14px; transition: 0.2s; }
        .nav-links a:hover { color: var(--gold); }
        @media (max-width: 650px) { .nav-links { display: none; } }

        /* Buttons */
        .btn-gold { background: linear-gradient(135deg, var(--gold-bright), var(--gold), var(--gold-dark)); color: #000; padding: 12px 24px; border-radius: 10px; text-decoration: none; font-weight: 700; font-size: 15px; display: inline-block; transition: 0.3s; border: none; cursor: pointer; }
        .btn-gold:hover { transform: translateY(-2px); box-shadow: 0 8px 25px rgba(212, 175, 55, 0.35); }
        .btn-outline { border: 1px solid var(--gold); color: var(--gold); padding: 11px 22px; border-radius: 10px; text-decoration: none; font-weight: 600; font-size: 15px; display: inline-block; transition: 0.3s; }
        .btn-outline:hover { background: rgba(212, 175, 55, 0.1); }

        /* Hero Section */
        .hero { text-align: center; padding: 80px 0 60px; }
        .status-badge { display: inline-flex; align-items: center; gap: 8px; padding: 6px 16px; background: rgba(212, 175, 55, 0.1); border: 1px solid rgba(212, 175, 55, 0.4); border-radius: 30px; color: var(--gold-bright); font-size: 13px; margin-bottom: 24px; }
        .dot { width: 8px; height: 8px; background: #22c55e; border-radius: 50%; box-shadow: 0 0 8px #22c55e; }
        .hero h1 { font-size: 40px; font-weight: 800; line-height: 1.2; margin-bottom: 20px; }
        .hero h1 span { color: var(--gold); }
        .hero p { color: var(--text-gray); max-width: 680px; margin: 0 auto 35px; font-size: 17px; }
        .hero-btns { display: flex; justify-content: center; gap: 15px; flex-wrap: wrap; }
        @media (max-width: 600px) { .hero h1 { fo
