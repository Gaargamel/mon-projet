---
title: Nom de votre projet
description: Courte description de votre projet pour Google.
---

# Nom de votre projet

Bienvenue sur la page officielle de mon projet. Ici, je partage l'avancement, les idées et les explications techniques de manière simple.

> **En résumé :** Écrivez ici en deux lignes l'objectif principal de votre projet.

<style>
.project-tabs {
  display: flex;
  flex-wrap: wrap;
  gap: 8px;
  margin: 24px 0 16px;
  border-bottom: 1px solid #d0d7de;
}

.project-tab {
  border: 1px solid transparent;
  border-bottom: 0;
  border-radius: 6px 6px 0 0;
  background: transparent;
  color: #57606a;
  cursor: pointer;
  font: inherit;
  font-weight: 600;
  padding: 10px 14px;
}

.project-tab:hover {
  background: #f6f8fa;
}

.project-tab[aria-selected="true"] {
  border-color: #d0d7de;
  background: #ffffff;
  color: #1a5fb4;
  margin-bottom: -1px;
}

.project-panel {
  border: 1px solid #d0d7de;
  border-top: 0;
  border-radius: 0 6px 6px 6px;
  padding: 16px 20px 20px;
}

.project-panel[hidden] {
  display: none;
}
</style>

<div class="project-tabs" role="tablist" aria-label="Catégories du projet">
  <button class="project-tab" id="tab-presentation" role="tab" aria-selected="true" aria-controls="panel-presentation">Présentation</button>
  <button class="project-tab" id="tab-schema" role="tab" aria-selected="false" aria-controls="panel-schema">Schéma</button>
  <button class="project-tab" id="tab-journal" role="tab" aria-selected="false" aria-controls="panel-journal">Journal</button>
  <button class="project-tab" id="tab-contact" role="tab" aria-selected="false" aria-controls="panel-contact">Liens et contact</button>
</div>

<section class="project-panel" id="panel-presentation" role="tabpanel" aria-labelledby="tab-presentation">

## Présentation générale

Expliquez ici comment votre projet est né et à qui il s'adresse. Vous pouvez écrire normalement, faire des listes ou mettre des mots en **gras** et en *italique*.

* **Point fort 1 :** Explication rapide.
* **Point fort 2 :** Explication rapide.
* **Point fort 3 :** Explication rapide.

</section>

<section class="project-panel" id="panel-schema" role="tabpanel" aria-labelledby="tab-schema" hidden>

## Schéma interactif du projet

Cliquez sur un hexagone ci-dessous pour découvrir les différentes parties du projet :

<div style="background: #f8f9fa; border: 1px solid #ddd; border-radius: 8px; padding: 20px; text-align: center; margin: 20px 0;">
  <svg width="320" height="140" viewBox="0 0 320 140">
    <polygon points="80,15 120,38 120,84 80,107 40,84 40,38" fill="#dce8f8" stroke="#1a5fb4" stroke-width="2" style="cursor:pointer" onclick="document.getElementById('info-hex').textContent='Partie 1 : Description de la première étape.'" />
    <polygon points="160,15 200,38 200,84 160,107 120,84 120,38" fill="#dce8f8" stroke="#1a5fb4" stroke-width="2" style="cursor:pointer" onclick="document.getElementById('info-hex').textContent='Partie 2 : Description de la deuxième étape.'" />
    <polygon points="240,15 280,38 280,84 240,107 200,84 200,38" fill="#dce8f8" stroke="#1a5fb4" stroke-width="2" style="cursor:pointer" onclick="document.getElementById('info-hex').textContent='Partie 3 : Description de la troisième étape.'" />
  </svg>
  <p id="info-hex" style="font-weight: bold; color: #1a5fb4; margin: 0;">Cliquez sur une case pour afficher les détails...</p>
</div>

</section>

<section class="project-panel" id="panel-journal" role="tabpanel" aria-labelledby="tab-journal" hidden>

## Journal d'avancement

* **Décembre 2026 :** Mise en ligne de la première version du site.
* **Prochaine étape :** Ajout des premiers schémas et prototypes.

</section>

<section class="project-panel" id="panel-contact" role="tabpanel" aria-labelledby="tab-contact" hidden>

## Liens et contact

* [Voir le dépôt GitHub du projet](https://github.com)
* Me contacter : `votre-email@exemple.com`

</section>

<script>
(function () {
  const tabs = Array.from(document.querySelectorAll('.project-tab'));

  tabs.forEach((tab, index) => {
    tab.addEventListener('click', () => {
      tabs.forEach((item) => item.setAttribute('aria-selected', 'false'));
      tab.setAttribute('aria-selected', 'true');

      document.querySelectorAll('.project-panel').forEach((panel) => {
        panel.hidden = panel.id !== tab.getAttribute('aria-controls');
      });
    });

    tab.addEventListener('keydown', (event) => {
      if (!['ArrowLeft', 'ArrowRight'].includes(event.key)) return;
      event.preventEventDefault;
      const direction = event.key === 'ArrowRight' ? 1 : -1;
      tabs[(index + direction + tabs.length) % tabs.length].focus();
      tabs[(index + direction + tabs.length) % tabs.length].click();
    });
  });
})();
</script>
