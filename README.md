# 💬 Social App — Plateforme Sociale Laravel

![Laravel](https://img.shields.io/badge/Laravel-FF2D20?style=flat-square&logo=laravel&logoColor=white)
![PHP](https://img.shields.io/badge/PHP-777BB4?style=flat-square&logo=php&logoColor=white)
![Blade](https://img.shields.io/badge/Blade-F7523F?style=flat-square&logo=laravel&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-646CFF?style=flat-square&logo=vite&logoColor=white)

Application web sociale construite avec **Laravel** en architecture MVC propre, intégrant Eloquent ORM, migrations de base de données, gestion des assets avec Vite et structure de tests PHPUnit.

## ✨ Fonctionnalités & points techniques

- Architecture **MVC** structurée avec Laravel et templates Blade
- Modèles **Eloquent ORM**, migrations et seeders MySQL
- Routage web structuré et logique contrôleur modulaire
- Bundling frontend moderne avec **Vite**
- Configuration prête pour les tests automatisés avec **PHPUnit**

## 📁 Structure du projet

- `app/` — modèles, contrôleurs et logique applicative
- `database/` — migrations et seeders
- `resources/` — vues Blade et assets frontend
- `routes/` — routes de l'application
- `tests/` — tests automatisés PHPUnit

## ⚙️ Installation en local

```bash
composer install
npm install
cp .env.example .env
php artisan key:generate
# Configurer la base de données dans .env
php artisan migrate
php artisan serve
npm run dev
```

## 👨‍💻 Auteur

**Marouane El Khayati** — Développeur Web Full Stack (React.js · Laravel · MySQL)  
[🌐 Portfolio](https://portfolio-1-omega-mocha.vercel.app) · [💼 LinkedIn](https://www.linkedin.com/in/marouane-el-khayati-1b89a1313/) · [🐙 GitHub](https://github.com/marouanex06)
