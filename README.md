# Holberton Portofolio: SOC — Cyber Threat Intelligence Dashboard

Plateforme SOC complète : Dashboard React + API backend sécurisée + Terminal cybersécurité fonctionnel.

Projet: **Cyber Threat Intelligence Dashboard (SOC)**
Équipe: Sedra, Isma, Maha — Holberton School

---

##  Structure du projet

```
soc-portfolio/
├── backend/ ← API Express (port 5000)
│ ├── server.js Point d'entrée + sécurité (helmet, CORS, rate limit)
│ ├── package.json
│ ├── .env.example À copier en .env
│ ├── middleware/
│ │ └── auth.js JWT verify + generate
│ ├── services/
│ │ ├── userStore.js Comptes utilisateurs (bcrypt hashé)
│ │ └── terminalEngine.js Moteur du terminal (nmap, ping, whois, ls, cd...)
│ └── routes/
│ ├── auth.js /api/auth/login /register /me
│ ├── terminal.js /api/terminal/exec /reset
│ ├── ip.js /api/ip/analyze/:ip /bulk
│ ├── alerts.js /api/alerts + stats
│ └── reports.js /api/reports
│
└── frontend/ ← React + Vite + Tailwind (port 3000)
├── index.html
├── package.json
├── vite.config.js Proxy /api → backend:5000
├── tailwind.config.js
├── postcss.config.js
└── src/
├── main.jsx
├── App.jsx Routing (react-router-dom)
├── index.css Thème SOC (dark, accents cyan/rouge)
├── hooks/
│ └── useAuth.jsx Contexte d'authentification
├── utils/
│ └── api.js Axios + intercepteur JWT
├── components/
│ └── Layout.jsx Sidebar + navigation
└── pages/
├── Login.jsx
├── Dashboard.jsx KPIs + graphiques (recharts)
├── Alerts.jsx Table d'alertes filtrable
├── IPAnalysis.jsx Analyse IP unique + en masse
├── Terminal.jsx  Terminal interactif fonctionnel
├── RedTeam.jsx Simulations d'attaques (éducatif)
└── Reports.jsx Génération/téléchargement de rapports
```

---

##  Installation

### 1. Backend

```bash
cd backend
npm install
cp .env.example .env
npm run dev
```
→ API disponible sur **http://localhost:5000**
→ Vérifier : http://localhost:5000/api/health

### 2. Frontend (dans un autre terminal)

```bash
cd frontend
npm install
npm run dev
```
→ Site disponible sur **http://localhost:3000**

### 3. Connexion

| Compte | Mot de passe |
|--------|----------------|
| isma | Holberton2026! |
| admin | Admin@SOC2026 |

---

## Sécurité implémentée (backend)

- **Helmet** : en-têtes HTTP sécurisés (CSP, X-Frame-Options, etc.)
- **CORS** restreint aux origines autorisées
- **Rate limiting** : 200 req/15min global, 10 req/15min sur `/auth` (anti-bruteforce)
- **bcryptjs** : mots de passe hashés (salt rounds 12)
- **JWT** : tokens signés, expiration 8h
- **express-validator** : validation stricte des entrées (login/register)
- **Limite de payload** : 10kb max sur le JSON body
- Aucune commande système réelle n'est exécutée — le terminal est un **simulateur** (aucun risque d'injection shell)

---

## Terminal — Fonctionnalités

Tapez `help` dans le terminal pour voir toutes les commandes.

**Navigation** : `ls`, `cd`, `pwd`, `cat`, `find`, `history`, `clear`
**Réseau** : `nmap`, `ping`, `traceroute`, `dig`, `whois`, `netstat`, `ifconfig`, `tcpdump`, `curl`
**Red Team** : `nikto`, `gobuster`, `hydra`, `sqlmap`, `hashcat`, `msfconsole`
**Système** : `ps`, `top`, `df`, `free`, `uname`, `whoami`, `env`

Raccourcis : `↑/↓` historique, `Tab` autocomplétion, `Ctrl+L` clear, `Ctrl+C` annuler.

---

##  Pages principales

- **Dashboard** : 4 KPIs (connexions échouées, IPs suspectes, attaques détectées, taux de détection), graphique d'activité 24h, répartition par type de menace, dernières alertes.
- **Alertes** : table complète filtrable (sévérité/statut), mise à jour de statut en direct, pagination.
- **Analyse IP** : recherche unique avec score d'abus, géolocalisation, tags, sources ; mode analyse en masse (jusqu'à 20 IPs).
- **Terminal** : terminal interactif complet avec vraies commandes simulées.
- **Red Team** : 6 simulations d'attaques (Port Scan, Brute Force, SQLi, XSS, DDoS, LFI) avec logs animés et référence MITRE ATT&CK.
- **Rapports** : création, filtrage par type, téléchargement en `.txt`.

---

##  Stack technique

**Frontend** : React 18, Vite, React Router, Tailwind CSS, Recharts, Lucide Icons, Axios
**Backend** : Express.js, JWT, bcryptjs, Helmet, express-rate-limit, express-validator

> Note : les données (alertes, IPs, utilisateurs) sont stockées **en mémoire** pour la démo. Pour la production, branchez MongoDB/PostgreSQL dans `backend/services/`.

---

## Build de production

```bash
# Frontend
cd frontend
npm run build # → dist/
npm run preview # tester le build

# Backend
cd backend
NODE_ENV=production npm start
```
