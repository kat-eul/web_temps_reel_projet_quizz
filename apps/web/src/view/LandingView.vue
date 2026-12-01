<script setup lang="ts">
const features = [
  {
    icon: '📝',
    title: 'Un quiz en quelques lignes',
    text: "Écrivez vos questions dans un fichier YAML lisible, sans outil compliqué. Titre, réponses et temps imparti tiennent dans un texte simple.",
  },
  {
    icon: '🖼️',
    title: 'Images, audio et vidéos',
    text: "Ajoutez une photo, un extrait audio ou un clip YouTube à n'importe quelle question, avec le format de réponse de votre choix.",
  },
  {
    icon: '⚡',
    title: 'Jeu en temps réel',
    text: "Créez une salle, partagez-la et jouez à plusieurs. Les réponses, les scores et le classement se mettent à jour en direct.",
  },
  {
    icon: '✅',
    title: 'Vérification immédiate',
    text: "Si votre quiz contient une erreur, Quizml vous indique précisément la question concernée avant la création de la salle.",
  },
];

const steps = [
  { number: '1', title: 'Rédigez votre quiz', text: 'Décrivez vos questions et vos réponses dans un bloc de texte YAML.' },
  { number: '2', title: 'Créez une salle', text: "Quizml valide le quiz et ouvre une salle que vos invités peuvent rejoindre." },
  { number: '3', title: 'Jouez ensemble', text: "L'animateur pilote la partie, les joueurs répondent et le classement final s'affiche." },
];
</script>

<template>
  <main class="landing">
    <header class="topbar">
      <span class="brand">Quizml</span>
      <nav class="topbar-actions">
        <router-link class="link-button" to="/login">Se connecter</router-link>
        <router-link class="cta-button small" to="/register">Créer un compte</router-link>
      </nav>
    </header>

    <section class="hero">
      <p class="eyebrow">Quiz interactifs en temps réel</p>
      <h1>Des quiz vivants, de la création au classement.</h1>
      <p class="hero-text">
        Quizml vous permet d'écrire vos quiz simplement, de créer une salle en un clic
        et de jouer avec vos proches, vos élèves ou vos collègues, chacun depuis son écran.
      </p>
      <div class="hero-actions">
        <router-link class="cta-button" to="/register">Créer mon compte</router-link>
        <router-link class="link-button large" to="/login">J'ai déjà un compte</router-link>
      </div>
    </section>

    <section class="features" aria-labelledby="features-title">
      <h2 id="features-title">Pourquoi Quizml ?</h2>
      <p class="section-intro">
        Une application pensée pour générer et animer des quiz sans effort technique.
      </p>
      <div class="feature-grid">
        <article v-for="feature in features" :key="feature.title" class="feature-card">
          <span class="feature-icon" aria-hidden="true">{{ feature.icon }}</span>
          <h3>{{ feature.title }}</h3>
          <p>{{ feature.text }}</p>
        </article>
      </div>
    </section>

    <section class="steps" aria-labelledby="steps-title">
      <h2 id="steps-title">Comment ça marche</h2>
      <ol class="step-list">
        <li v-for="step in steps" :key="step.number" class="step">
          <span class="step-number">{{ step.number }}</span>
          <div>
            <h3>{{ step.title }}</h3>
            <p>{{ step.text }}</p>
          </div>
        </li>
      </ol>
    </section>

    <section class="final-cta">
      <h2>Prêt à lancer votre premier quiz ?</h2>
      <p>La création de compte prend moins d'une minute.</p>
      <router-link class="cta-button" to="/register">Commencer maintenant</router-link>
    </section>

    <footer class="footer">
      <span>Quizml</span>
      <router-link to="/login">Connexion</router-link>
    </footer>
  </main>
</template>

<style scoped>
.landing {
  min-height: 100vh;
  font-family: Arial, sans-serif;
  color: #1f2937;
  background: linear-gradient(135deg, #f5f7ff, #eef7f2);
}

.topbar {
  display: flex;
  justify-content: space-between;
  align-items: center;
  max-width: 1100px;
  margin: 0 auto;
  padding: 1.25rem 1.5rem;
}

.brand {
  font-size: 1.5rem;
  font-weight: 800;
  color: #2563eb;
}

.topbar-actions {
  display: flex;
  align-items: center;
  gap: 0.75rem;
}

.hero,
.features,
.steps,
.final-cta {
  max-width: 1100px;
  margin: 0 auto;
  padding: 3rem 1.5rem;
}

.hero {
  text-align: center;
  padding-top: 2rem;
}

.eyebrow {
  margin: 0 0 0.75rem;
  color: #2563eb;
  text-transform: uppercase;
  letter-spacing: 0.08em;
  font-size: 0.8rem;
  font-weight: 700;
}

h1 {
  margin: 0 auto 1rem;
  max-width: 800px;
  font-size: clamp(2rem, 5vw, 3.25rem);
  line-height: 1.15;
  color: #111827;
}

.hero-text {
  max-width: 640px;
  margin: 0 auto 2rem;
  font-size: 1.125rem;
  line-height: 1.6;
  color: #4b5563;
}

.hero-actions,
.final-cta {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 1rem;
}

.hero-actions {
  flex-direction: row;
  justify-content: center;
  flex-wrap: wrap;
}

.features h2,
.steps h2,
.final-cta h2 {
  margin: 0 0 0.5rem;
  text-align: center;
  font-size: 1.75rem;
  color: #111827;
}

.section-intro,
.final-cta p {
  margin: 0 0 2rem;
  text-align: center;
  color: #4b5563;
}

.final-cta p {
  margin: 0;
}

.feature-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(230px, 1fr));
  gap: 1.25rem;
}

.feature-card {
  background: white;
  border-radius: 16px;
  padding: 1.5rem;
  box-shadow: 0 14px 30px rgba(15, 23, 42, 0.06);
}

.feature-icon {
  font-size: 2rem;
}

.feature-card h3,
.step h3 {
  margin: 0.75rem 0 0.5rem;
  color: #111827;
  font-size: 1.05rem;
}

.feature-card p,
.step p {
  margin: 0;
  line-height: 1.5;
  color: #4b5563;
}

.step-list {
  display: grid;
  gap: 1rem;
  margin: 0;
  padding: 0;
  list-style: none;
}

.step {
  display: flex;
  gap: 1rem;
  align-items: flex-start;
  background: white;
  border-radius: 14px;
  padding: 1.25rem;
  box-shadow: 0 10px 24px rgba(15, 23, 42, 0.05);
}

.step h3 {
  margin-top: 0;
}

.step-number {
  flex: 0 0 auto;
  display: grid;
  place-items: center;
  width: 2.25rem;
  height: 2.25rem;
  border-radius: 50%;
  background: #2563eb;
  color: white;
  font-weight: 700;
}

.final-cta {
  margin-bottom: 2rem;
  padding: 3rem 1.5rem;
  background: white;
  border-radius: 18px;
  max-width: 900px;
  box-shadow: 0 14px 30px rgba(15, 23, 42, 0.06);
}

.cta-button,
.link-button {
  display: inline-block;
  border-radius: 10px;
  padding: 0.9rem 1.4rem;
  font-weight: 700;
  text-decoration: none;
  transition: transform 0.1s ease;
}

.cta-button {
  background: #16a34a;
  color: white;
}

.cta-button.small {
  padding: 0.6rem 1rem;
  font-size: 0.95rem;
}

.link-button {
  color: #2563eb;
  border: 2px solid #2563eb;
  background: transparent;
}

.link-button.large {
  padding: 0.85rem 1.4rem;
}

.link-button.small {
  padding: 0.6rem 1rem;
  font-size: 0.95rem;
}

.cta-button:hover,
.link-button:hover {
  transform: translateY(-1px);
}

.footer {
  display: flex;
  justify-content: space-between;
  max-width: 1100px;
  margin: 0 auto;
  padding: 1.5rem;
  color: #6b7280;
  font-size: 0.9rem;
  border-top: 1px solid #e5e7eb;
}

.footer a {
  color: #2563eb;
  text-decoration: none;
}

@media (max-width: 600px) {
  .topbar {
    flex-direction: column;
    gap: 1rem;
  }
}
</style>