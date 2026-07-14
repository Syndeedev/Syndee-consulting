<template>
  <section class="legal" style="border-top: none">
    <div class="wrap">
      <div class="legal-head">
        <div class="tag">§ LEGAL — TERMS OF SERVICE</div>
        <h1>Terms of Service</h1>
        <div class="legal-meta">
          <span><strong>EFFECTIVE</strong> {{ effective }}</span>
          <span><strong>DWG NO.</strong> PL-002-TOS</span>
        </div>
      </div>

      <div class="legal-body">
        <p>
          These Terms of Service ("Terms") govern your access to and use of the
          Syndee Consult website and any related services (collectively, the
          "Site"). By accessing or using the Site, you agree to be bound by
          these Terms. If you do not agree, please do not use the Site.
        </p>

        <h2><span class="sec-no">§1.0</span> Who we are</h2>
        <p>
          Syndee Consult ("Syndee Consult", "we", "us", or "our") is a
          remote-first software consultancy. These Terms cover use of our
          website only. Any consulting engagement is governed by a separate
          written agreement signed by both parties, which controls in the event
          of any conflict with these Terms.
        </p>

        <h2><span class="sec-no">§2.0</span> Use of the Site</h2>
        <p>
          You agree to use the Site only for lawful purposes. You agree not to:
        </p>
        <ul>
          <li>
            Use the Site in any way that violates applicable law or regulation.
          </li>
          <li>
            Attempt to gain unauthorized access to the Site, its servers, or any
            connected systems.
          </li>
          <li>
            Interfere with or disrupt the integrity or performance of the Site,
            including by introducing malware or automated scraping that degrades
            service.
          </li>
          <li>
            Reproduce, duplicate, or resell any part of the Site without our
            prior written permission.
          </li>
        </ul>

        <h2><span class="sec-no">§3.0</span> Intellectual property</h2>
        <p>
          The Site and all of its content, including text, design, graphics,
          logos, and the Syndee Consult name and marks are owned by or licensed
          to us and are protected by intellectual property laws. Case studies,
          client names, and metrics shown on the Site are presented for
          illustrative purposes. Nothing on the Site grants you any license to
          our intellectual property except as expressly stated.
        </p>

        <h2><span class="sec-no">§4.0</span> No professional advice</h2>
        <p>
          Content on the Site is provided for general informational purposes and
          does not constitute professional, technical, legal, or financial
          advice. Any statements about outcomes, timelines, or results describe
          past illustrative engagements and are not a guarantee of future
          results.
        </p>

        <h2><span class="sec-no">§5.0</span> Third-party links</h2>
        <p>
          The Site may contain links to third-party websites or resources. We do
          not control and are not responsible for the content, policies, or
          practices of any third party. Following such links is at your own
          risk.
        </p>

        <h2><span class="sec-no">§6.0</span> Disclaimer of warranties</h2>
        <p>
          The Site is provided on an "as is" and "as available" basis. To the
          fullest extent permitted by law, we disclaim all warranties, express
          or implied, including warranties of merchantability, fitness for a
          particular purpose, and non-infringement. We do not warrant that the
          Site will be uninterrupted, error-free, or free of harmful components.
        </p>

        <h2><span class="sec-no">§7.0</span> Limitation of liability</h2>
        <p>
          To the fullest extent permitted by law, Syndee Consult will not be
          liable for any indirect, incidental, special, consequential, or
          punitive damages, or any loss of profits or data, arising out of or
          related to your use of the Site, even if we have been advised of the
          possibility of such damages.
        </p>

        <h2><span class="sec-no">§8.0</span> Changes to these Terms</h2>
        <p>
          We may update these Terms from time to time. When we do, we will
          revise the "Effective" date above. Your continued use of the Site
          after changes take effect constitutes acceptance of the revised Terms.
        </p>

        <h2><span class="sec-no">§9.0</span> Governing law</h2>
        <p>
          These Terms are governed by the laws applicable to the jurisdiction in
          which Syndee Consult is established, without regard to conflict-of-law
          principles. Any disputes will be subject to the exclusive jurisdiction
          of the courts of that jurisdiction.
        </p>

        <h2><span class="sec-no">§10.0</span> Contact</h2>
        <p>
          Questions about these Terms can be sent to
          <a href="mailto:cynthia@trysyndee.com">cynthia@trysyndee.com</a>.
        </p>

        <div class="legal-note">
          This document is a general template and does not constitute legal
          advice. Please have it reviewed by qualified counsel before relying on
          it in production.
        </div>
      </div>
    </div>
  </section>
</template>

<script setup>
const effective = "July 14, 2026";

useHead({
  title: "Terms of Service — Syndee Consult",
  meta: [
    {
      name: "description",
      content: "The terms governing use of the Syndee Consult website.",
    },
  ],
});
</script>
