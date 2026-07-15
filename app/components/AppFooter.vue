<template>
  <footer>
    <div class="wrap">
      <div class="titleblock">
        <div class="tb-row">
          <div class="tb-cell">
            <div class="tb-label">FIRM</div>
            <div class="tb-value">Syndee Software Services</div>
          </div>
          <div class="tb-cell">
            <div class="tb-label">DRAWN BY</div>
            <div class="tb-value">Engineering, Syndee Software Services</div>
          </div>
          <div class="tb-cell">
            <div class="tb-label">SCALE</div>
            <div class="tb-value">2-4 engineers / engagement</div>
          </div>
          <div class="tb-cell">
            <div class="tb-label">REV.</div>
            <div class="tb-value">A - {{ year }}</div>
          </div>
        </div>
        <div class="tb-row">
          <div class="tb-cell">
            <div class="tb-label">CONTACT</div>
            <div class="tb-value">
              <a href="mailto:cynthia@trysyndee.com">cynthia@trysyndee.com</a>
            </div>
          </div>
          <div class="tb-cell">
            <div class="tb-label">LOCATION</div>
            <div class="tb-value">Remote-first</div>
          </div>
          <div class="tb-cell">
            <div class="tb-label">FOUNDED</div>
            <div class="tb-value">2025</div>
          </div>
          <!-- <div class="tb-cell">
            <div class="tb-label">DWG NO.</div>
            <div class="tb-value">PL-001-IDX</div>
          </div> -->
        </div>
      </div>
      <div class="footer-bottom">
        <span>© {{ year }} SYNDEE SOFTWARE SERVICES</span>
        <div class="footer-legal">
          <NuxtLink to="/terms">Terms of Service</NuxtLink>
          <NuxtLink to="/privacy">Privacy Policy</NuxtLink>
        </div>
        <span>BUILT TRUE</span>
      </div>
    </div>
  </footer>
</template>

<script setup>
const year = new Date().getFullYear();
</script>
