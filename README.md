# SwingTrader AI Advisor

Ein interaktiver Swing-Trading-Advisor mit Trading-Setups, Risiko-Management und Export-Funktionen.

## Live Demo

**https://[username].github.io/swing-trading-advisor/**

(Ersetze `[username]` mit deinem GitHub-Namen nach dem Deployment)

## Features

- **25 Momentum Breakout Setups** - Trading-Ausbrüche mit höherer Volatilität
- **25 Mean Reversion Setups** - Pullback-Strategien mit höherer Trefferquote
- **Live Kurse** - NASDAQ/NYSE Status mit Close-Kurs Anzeige
- **Automatische Ordergrößen-Berechnung** - Basierend auf Kontogröße und Risiko-Prozentsatz
- **Bracket Order Export** - Für Interactive Brokers TWS
- **Pine Script Export** - Für TradingView Automatisierung
- **Filter & CSV Export** - Für Excel-Analyse
- **Detail-Ansicht** - Alle KPIs pro Setup
- **Anleitung** - Strategien, Spalten-Erklärungen, How-To

## Deployment auf GitHub Pages

### Schritt 1: Repository erstellen

1. Gehe zu [github.com/new](https://github.com/new)
2. Repository-Name: `swing-trading-advisor`
3. Sichtbarkeit: Public
4. "Create repository"

### Schritt 2: Dateien hochladen

1. Klicke auf "uploading an existing file"
2. Ziehe die Datei `index.html` aus dem `docs` Ordner hierher
3. Oder nutze Git:

```bash
cd docs
git init
git add index.html
git commit -m "Initial commit"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/swing-trading-advisor.git
git push -u origin main
```

### Schritt 3: GitHub Pages aktivieren

1. In deinem Repository → Settings → Pages
2. Source: "Deploy from a branch"
3. Branch: `main` / `(root)`
4. Save
5. Warte 1-2 Minuten

### Schritt 4: App nutzen

Die App ist jetzt unter:
`https://YOUR_USERNAME.github.io/swing-trading-advisor/`

## Strategien

### Momentum Breakout
- **Win-Rate:** 54-58%
- **Expectancy:** +0.41R
- **Bedingungen:** Bullische Marktphasen, starke Sektor-Rotation
- **Einstieg:** BUY_STOP bei Ausbruch über Widerstand

### Mean Reversion Pullback
- **Win-Rate:** 61-65%
- **Expectancy:** +0.47R
- **Bedingungen:** Korrekturphasen, Seitwärtsmärkte
- **Einstieg:** LIMIT am Support-Pullback

## Handelstage

US-Börsen (NASDAQ/NYSE):
- **Öffnungszeit:** 09:30 EST
- **Schlusszeit:** 16:00 EST
- **Geschlossen:** Wochenenden + Feiertage

Kurse außerhalb der Handelszeiten werden als "Close" markiert.

## Lizenz

MIT License - Frei verwendbar und anpassbar.
