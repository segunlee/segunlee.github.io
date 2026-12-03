<script setup>
import icon from '../assets/images/workoutcast-icon.png'
import shot1 from '../assets/images/workoutcast-ko-1.png'
import shot2 from '../assets/images/workoutcast-ko-2.png'
import shot3 from '../assets/images/workoutcast-ko-3.png'
import shot4 from '../assets/images/workoutcast-ko-4.png'
import shot5 from '../assets/images/workoutcast-ko-5.png'

const screenshots = [
  { src: shot1, alt: 'WorkoutCast calendar permission onboarding' },
  { src: shot2, alt: 'WorkoutCast health permission onboarding' },
  { src: shot3, alt: 'WorkoutCast sync settings' },
  { src: shot4, alt: 'WorkoutCast event title display settings' },
  { src: shot5, alt: 'WorkoutCast workout filter settings' },
]
</script>

<template>
  <section class="hero">
    <div class="fade-in">
      <span class="badge">iOS 26+</span>
      <div>
        <img :src="icon" alt="WorkoutCast App Icon" width="88" height="88" style="border-radius: 20px" />
      </div>
      <h1 class="hero-title">WorkoutCast</h1>
      <p class="hero-lead">
        WorkoutCast automatically shows your Apple Watch workouts in the iPhone Calendar app. When a workout
        finishes, an event is created in a dedicated "Workout Log" calendar, and iCloud keeps it in sync across
        all your devices.
      </p>
      <div class="hero-actions">
        <a class="button primary" href="https://apps.apple.com/app/id6841232986" target="_blank" rel="noopener">Download on the App Store</a>
        <a class="button secondary" href="mailto:segunleedev@gmail.com">Contact</a>
        <RouterLink class="button secondary" to="/workoutcast-privacy">Privacy Policy</RouterLink>
      </div>
    </div>
    <div class="hero-card fade-in">
      <h3>On-device by design</h3>
      <p>No server, no ads, no tracking. Health data is read-only and never leaves your device.</p>
    </div>
  </section>

  <section class="section">
    <h2 class="section-title">Key Features</h2>
    <div class="cards">
      <article class="card">
        <h3>Automatic logging</h3>
        <ul class="feature-list">
          <li>Creates calendar events in the background when a workout finishes</li>
          <li>Safe sync that never duplicates the same workout</li>
          <li>Optional notification when new events are added</li>
        </ul>
      </article>
      <article class="card">
        <h3>Your title, your way</h3>
        <ul class="feature-list">
          <li>Choose emoji, workout type, duration, distance, calories, or heart rate</li>
          <li>Full metrics are always saved in the event notes</li>
        </ul>
      </article>
      <article class="card">
        <h3>Filters & history</h3>
        <ul class="feature-list">
          <li>Set how far back past workouts are shown</li>
          <li>Filter by workout type</li>
          <li>iCloud calendar sync across devices</li>
        </ul>
      </article>
    </div>
  </section>

  <section class="section">
    <h2 class="section-title">Screens</h2>
    <div class="screen-grid">
      <div v-for="(shot, index) in screenshots" :key="index" class="screen">
        <img :src="shot.src" :alt="shot.alt" loading="lazy" />
      </div>
    </div>
  </section>

  <section class="section">
    <h2 class="section-title">Support</h2>
    <p class="section-lead">Requires Apple Watch workout data in Health, plus Calendar access. For support or feedback, email us.</p>
    <div class="hero-actions">
      <a class="button primary" href="mailto:segunleedev@gmail.com">Email support</a>
      <RouterLink class="button secondary" to="/workoutcast-privacy">Privacy Policy</RouterLink>
    </div>
  </section>

  <footer class="footer">
    <div>© 2026 LEE SEGUN. All rights reserved.</div>
    <div><RouterLink to="/">Back to Home</RouterLink></div>
  </footer>
</template>
