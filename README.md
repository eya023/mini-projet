<!DOCTYPE html>
<html lang="fr">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Prévention National : Sécurité Numérique</title>
    <style>
        /* Couleurs Officielles */
        :root {
            --bleu-france: #000091;
            --rouge-alerte: #e1000f;
            --gris-fond: #f6f6f6;
        }

        body {
            font-family: Arial, sans-serif;
            margin: 0;
            padding: 0;
            background-color: var(--gris-fond);
            color: #333;
        }

        /* En-tête type Gouvernement */
        header {
            background-color: white;
            padding: 20px 10%;
            border-bottom: 3px solid var(--bleu-france);
            display: flex;
            justify-content: space-between;
            align-items: center;
        }

        .logo {
            font-weight: bold;
            text-transform: uppercase;
            letter-spacing: 1px;
            border-left: 4px solid var(--bleu-france);
            padding-left: 10px;
        }

        /* Section Principale (Héro) */
        .hero {
            background-color: var(--bleu-france);
            color: white;
            padding: 60px 10%;
            text-align: center;
        }

        .hero h1 { font-size: 2.5em; margin-bottom: 20px; }

        /* Conteneur de Prévention */
        .container {
            max-width: 1100px;
            margin: -40px auto 40px;
            background: white;
            padding: 40px;
            border-radius: 8px;
            box-shadow: 0 4px 20px rgba(0,0,0,0.1);
        }

        .grid {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 30px;
            margin-top: 30px;
        }

        .card {
            border: 1px solid #ddd;
            padding: 20px;
            border-radius: 5px;
            border-top: 5px solid var(--bleu-france);
        }

        .card.alerte { border-top-color: var(--rouge-alerte); }

        /* Bouton d'action */
        .btn {
            display: inline-block;
            background: var(--bleu-france);
            color: white;
            padding: 12px 25px;
            text-decoration: none;
            border-radius: 4px;
            margin-top: 20px;
        }

        footer {
            text-align: center;
            padding: 30px;
            font-size: 0.9em;
            color: #666;
        }
    </style>
</head>
<body>

<header>
    <div class="logo">République<br>Française<br><span style="font-size: 0.8em; color: #666;">Liberté, Égalité, Fraternité</span></div>
    <div style="font-weight: bold;">Cyber-Prévention 2026</div>
</header>

<section class="hero">
    <h1>Protéger votre vie numérique</h1>
    <p>Le portail officiel pour comprendre et agir contre les menaces informatiques.</p>
</section>

<div class="container">
    <h2>Les bons réflexes face au piratage</h2>
    <p>Chaque année, des milliers de citoyens sont victimes de phishing ou de vol de données. Voici comment vous protéger.</p>

    <div class="grid">
        <div class="card">
            <h3>1. Mots de passe robustes</h3>
            <p>Un mot de passe sûr est la première barrière. Utilisez des gestionnaires de mots de passe et activez la double authentification (2FA).</p>
        </div>
        <div class="card">
            <h3>2. Mises à jour système</h3>
            <p>Les failles de sécurité sont corrigées par les mises à jour. Ne les ignorez jamais sur votre ordinateur ou smartphone.</p>
        </div>
        <div class="card alerte">
            <h3>3. Phishing (Hameçonnage)</h3>
            <p>Attention aux e-mails demandant vos coordonnées bancaires. L'administration ne vous demandera jamais votre code secret par mail.</p>
        </div>
        <div class="card">
            <h3>4. Sauvegardes régulières</h3>
            <p>En cas de "Ransomware" (logiciel de rançon), vos sauvegardes externes sont votre seule garantie de récupérer vos fichiers.</p>
        </div>
    </div>

    <center>
        <a href="#" class="btn">Signaler une tentative de piratage</a>
    </center>
</div>

<footer>
    © 2026 - Plateforme de sensibilisation à la cybersécurité - Projet personnel - Lycée Guillaume Apollinaire
</footer>

</body>
</html>
