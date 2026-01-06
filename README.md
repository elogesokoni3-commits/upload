# Site web du Chœur Les Chérubins avec Python (Flask)
# Installation : pip install flask
# IMPORTANT : ce fichier est conçu pour fonctionner dans des environnements
# sandboxés SANS support de multiprocessing.
# ➜ Le serveur Flask n'est PAS lancé automatiquement.
# ➜ Les tests peuvent être exécutés sans erreur.

from flask import Flask, render_template_string

app = Flask(__name__)

# --------------------
# Pages HTML communes
# --------------------
BASE_STYLE = """
<style>
    body {font-family: Arial, sans-serif; margin:0; background:#f4f6f8;}
    header {background:#0b3c5d; color:white; padding:20px; text-align:center;}
    nav {background:#1f6f8b; padding:10px; text-align:center;}
    nav a {color:white; margin:0 15px; text-decoration:none; font-weight:bold;}
    section {padding:30px; text-align:center;}
    footer {background:#0b3c5d; color:white; text-align:center; padding:10px;}
</style>
"""

NAVIGATION = """
<nav>
    <a href="/">Accueil</a>
    <a href="/apropos">À propos</a>
    <a href="/activites">Activités</a>
    <a href="/contact">Contact</a>
</nav>
"""

# --------------------
# Page Accueil
# --------------------
@app.route("/")
def accueil():
    return render_template_string(f"""
    <!DOCTYPE html>
    <html lang="fr">
    <head>
        <meta charset="UTF-8">
        <title>Chœur Les Chérubins</title>
        {BASE_STYLE}
    </head>
    <body>
        <header>
            <h1>Chœur Les Chérubins</h1>
            <p>Devise : Amour – Paix – Pardon</p>
        </header>
        {NAVIGATION}
        <section>
            <h2>Bienvenue</h2>
            <p>Le Chœur Les Chérubins est un chœur engagé au service de la liturgie,
            de la paix et de l’unité à travers le chant.</p>
        </section>
        <footer>
            <p>© 2026 Chœur Les Chérubins – Tous droits réservés</p>
        </footer>
    </body>
    </html>
    """)

# --------------------
# Page À propos
# --------------------
@app.route("/apropos")
def apropos():
    return render_template_string(f"""
    <!DOCTYPE html>
    <html lang="fr"><head><meta charset="UTF-8">{BASE_STYLE}</head>
    <body>
        <header><h1>À propos</h1></header>
        {NAVIGATION}
        <section>
            <p>Notre mission est d’annoncer l’amour de Dieu par le chant sacré.</p>
        </section>
    </body></html>
    """)

# --------------------
# Page Activités
# --------------------
@app.route("/activites")
def activites():
    return render_template_string(f"""
    <!DOCTYPE html>
    <html lang="fr"><head><meta charset="UTF-8">{BASE_STYLE}</head>
    <body>
        <header><h1>Nos Activités</h1></header>
        {NAVIGATION}
        <section>
            <p>Messes, concerts, actions caritatives et formations chorales.</p>
        </section>
    </body></html>
    """)

# --------------------
# Page Contact
# --------------------
@app.route("/contact")
def contact():
    return render_template_string(f"""
    <!DOCTYPE html>
    <html lang="fr"><head><meta charset="UTF-8">{BASE_STYLE}</head>
    <body>
        <header><h1>Contact</h1></header>
        {NAVIGATION}
        <section>
            <p>Email : choerlescherubins@email.com</p>
        </section>
    </body></html>
    """)

# --------------------
# Tests automatiques (sans serveur)
# --------------------
def test_routes_status_codes():
    client = app.test_client()
    assert client.get("/").status_code == 200
    assert client.get("/apropos").status_code == 200
    assert client.get("/activites").status_code == 200
    assert client.get("/contact").status_code == 200


def test_routes_content_utf8():
    client = app.test_client()
    assert "Chœur Les Chérubins" in client.get("/").data.decode("utf-8")
    assert "À propos" in client.get("/apropos").data.decode("utf-8")
    assert "Activités" in client.get("/activites").data.decode("utf-8")
    assert "Contact" in client.get("/contact").data.decode("utf-8")


def test_navigation_links_present():
    client = app.test_client()
    html = client.get("/").data.decode("utf-8")
    assert "/apropos" in html
    assert "/activites" in html
    assert "/contact" in html


# --------------------
# Point d'entrée contrôlé
# --------------------
# NOTE :
# Dans cet environnement, lancer app.run() provoque une erreur
# ModuleNotFoundError: _multiprocessing
#
# ➜ Le serveur DOIT être lancé uniquement dans un environnement local réel.
#
# Exemple LOCAL uniquement :
# if __name__ == "__main__":
#     app.run(debug=False)
