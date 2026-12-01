<!-- readme-explicatif-fr -->

# WP Motion · Relier deux pages par le mouvement

Ajouter des transitions entre pages WordPress et définir des continuités visuelles pour certains éléments.

*Version documentée sur la branche `main`, révision `c8515212`.*

![Réglages de transitions de WP Motion sur WordPress.](docs/readme/01-apercu.webp)

*Réglages de transitions de WP Motion sur WordPress.* [Source](https://github.com/JLG-WOCFR-DEV/WP-Motion/blob/c85152123c9317356e91a617c1963b9a89d67657/wp-motion.php)

## L’idée centrale

View Transitions apparie deux états par un nom partagé. Les tokens règlent le mouvement et les exclusions définissent les routes et cas où les transitions s’appliquent.

## Suivre le code

- [`wp-motion.php`](https://github.com/JLG-WOCFR-DEV/WP-Motion/blob/c85152123c9317356e91a617c1963b9a89d67657/wp-motion.php)
- [`includes/class-view-transitions.php`](https://github.com/JLG-WOCFR-DEV/WP-Motion/blob/c85152123c9317356e91a617c1963b9a89d67657/includes/class-view-transitions.php)
- [`includes/class-shared-elements.php`](https://github.com/JLG-WOCFR-DEV/WP-Motion/blob/c85152123c9317356e91a617c1963b9a89d67657/includes/class-shared-elements.php)
- [`includes/class-exclusions.php`](https://github.com/JLG-WOCFR-DEV/WP-Motion/blob/c85152123c9317356e91a617c1963b9a89d67657/includes/class-exclusions.php)
- [`includes/class-tokens.php`](https://github.com/JLG-WOCFR-DEV/WP-Motion/blob/c85152123c9317356e91a617c1963b9a89d67657/includes/class-tokens.php)

## Stack technique

WordPress, PHP, CSS View Transitions et Motion.

## Essayer

Sur un site de test, donner un nom de transition partagé à un élément de liste et sa fiche. Comparer la navigation normale et le parcours avec réduction du mouvement.

Installer le dossier contenant `wp-motion.php` sous `wp-content/plugins`, puis activer l’extension dans WordPress.

## Pour aller plus loin

- [Guide d’origine](README-GUIDE.md)
- [Tutoriel Nodevember de yapitw, modèle éditorial](https://github.com/yapitw/nodevember/blob/main/2026/day02-furniture-v3-corner/tutorial/README.md)
