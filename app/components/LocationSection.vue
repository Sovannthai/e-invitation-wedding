<script setup>
const { t, locale } = useLang();

/* Opens the Google Maps app on phones, the website on desktop. Each
   celebration's link is in shared/utils/weddingEvent.js. */
const event = useWeddingEvent();

/* Split the address into village / commune / district / province so each
   name wraps as a whole (Khmer has no spaces inside words to break on). */
const addressParts = computed(() =>
  t("location.address")
    .split(/(?<=,)\s+|\s+(?=ឃុំ|ស្រុក|ខេត្ត)/)
);

/* A map on the page itself: chat apps' built-in browsers (Messenger,
   Telegram…) on Android often can't hand the Maps link over to the Maps
   app and show a blank page, but this loads everywhere. */
const embedUrl = computed(
  () =>
    `https://maps.google.com/maps?q=${event.value.coords}&z=15&hl=${locale.value}&output=embed`
);

/* New tab on desktop only: some in-app browsers on phones ignore
   target="_blank" links, so the button did nothing there. Phones get a
   plain link, also before the page has finished loading. */
const newTab = ref(false);
onMounted(() => {
  newTab.value = window.matchMedia("(hover: hover) and (pointer: fine)").matches;
});
</script>

<template>
  <section id="location" class="location-section">
    <h2 class="section-title" data-aos="fade-up">{{ t("location.title") }}</h2>

    <div class="location-card" data-aos="fade-up" data-aos-delay="100">
      <span class="location-pin" aria-hidden="true">
        <v-icon>mdi-map-marker-radius</v-icon>
      </span>

      <address class="location-address">
        <span v-for="(part, i) in addressParts" :key="i">{{ part }}</span>
      </address>

      <div class="location-map">
        <iframe
          :src="embedUrl"
          :title="t('location.title')"
          loading="lazy"
          referrerpolicy="no-referrer-when-downgrade"
          allowfullscreen
        />
      </div>

      <p class="location-hint">{{ t("location.hint") }}</p>

      <a
        class="location-btn"
        :href="event.mapUrl"
        :target="newTab ? '_blank' : undefined"
        rel="noopener"
      >
        <v-icon>mdi-google-maps</v-icon>{{ t("location.open") }}
      </a>
    </div>
  </section>
</template>

<style scoped>
.location-section {
  padding: 56px 20px;
  text-align: center;
}

.section-title {
  margin-bottom: 24px;
}

.location-card {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 14px;
  width: min(100%, 460px);
  margin: 0 auto;
  padding: 30px 24px;
  border-radius: 24px;
  background: var(--surface);
  backdrop-filter: blur(10px);
  -webkit-backdrop-filter: blur(10px);
  border: 1px solid var(--surface-edge);
  box-shadow: 0 8px 22px rgba(80, 90, 70, 0.12);
}

.location-pin {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  width: 60px;
  height: 60px;
  border-radius: 50%;
  background: #fff;
  border: 1px solid rgba(157, 128, 70, 0.3);
  box-shadow: 0 6px 16px rgba(80, 90, 70, 0.12);
}
.location-pin :deep(.v-icon) {
  font-size: 30px;
  color: #d9475b;
}

.location-address {
  margin: 0;
  max-width: 30ch;
  font-style: normal;
  font-family: "Kantumruy Pro", "Lexend", sans-serif;
  font-size: clamp(15px, 3.9vw, 17px);
  font-weight: 600;
  line-height: 1.8;
  color: var(--ink, #3a3a2e);
}
.location-address span {
  display: inline-block;
  white-space: nowrap;
  margin: 0 0.2em;
}

.location-map {
  width: 100%;
  aspect-ratio: 4 / 3;
  overflow: hidden;
  border-radius: 16px;
  border: 1px solid var(--surface-edge);
  background: #eef0e8;
  box-shadow: 0 6px 16px rgba(80, 90, 70, 0.1);
}
.location-map iframe {
  display: block;
  width: 100%;
  height: 100%;
  border: 0;
}

.location-hint {
  margin: 0;
  max-width: 34ch;
  font-family: "Lexend", "Kantumruy Pro", sans-serif;
  font-size: clamp(13px, 3.3vw, 15px);
  line-height: 1.9;
  color: var(--ink-soft);
}

.location-btn {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  gap: 10px;
  width: 100%;
  min-height: 52px;
  padding: 0 24px;
  border-radius: 999px;
  font-family: "Lexend", "Kantumruy Pro", sans-serif;
  font-size: clamp(15px, 3.6vw, 16px);
  font-weight: 700;
  color: #fff;
  text-decoration: none;
  background: linear-gradient(180deg, #e6c25c, #c8971f);
  box-shadow: 0 10px 24px rgba(200, 151, 31, 0.4);
  transition: transform 0.2s ease, box-shadow 0.2s ease;
}
.location-btn:hover {
  transform: translateY(-2px);
  box-shadow: 0 14px 28px rgba(200, 151, 31, 0.5);
}
.location-btn :deep(.v-icon) {
  font-size: 22px;
}

@media (max-width: 640px) {
  .location-section {
    padding: 40px 16px;
  }
}
</style>
