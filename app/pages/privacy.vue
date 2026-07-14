<template>
  <section class="legal" style="border-top: none">
    <div class="wrap">
      <div class="legal-head">
        <div class="tag">§ LEGAL — PRIVACY POLICY</div>
        <h1>Privacy Policy</h1>
        <div class="legal-meta">
          <span><strong>EFFECTIVE</strong> {{ effective }}</span>
          <span><strong>DWG NO.</strong> PL-003-PRV</span>
        </div>
      </div>

      <div class="legal-body">
        <p>
          This Privacy Policy explains how Syndee Consult ("we", "us", or "our")
          handles information when you visit our website or contact us
          (collectively, the "Site"). We keep data collection to the minimum
          needed to run our business and respond to you.
        </p>

        <h2><span class="sec-no">§1.0</span> Information we collect</h2>
        <ul>
          <li>
            <strong>Information you give us.</strong> When you email us or start
            a brief, we receive your name, email address, and anything you choose
            to include about your project.
          </li>
          <li>
            <strong>Usage data.</strong> Like most websites, our hosting provider
            may automatically log technical data such as IP address, browser
            type, and pages visited, for security and performance purposes.
          </li>
          <li>
            <strong>Cookies.</strong> The Site uses only the cookies strictly
            necessary for it to function. We do not use advertising or
            third-party tracking cookies.
          </li>
        </ul>

        <h2><span class="sec-no">§2.0</span> How we use information</h2>
        <p>We use the information we collect to:</p>
        <ul>
          <li>Respond to your inquiries and discuss potential engagements.</li>
          <li>Operate, maintain, and secure the Site.</li>
          <li>Comply with legal obligations.</li>
        </ul>
        <p>
          We do not sell your personal information, and we do not use it for
          automated decision-making or profiling.
        </p>

        <h2><span class="sec-no">§3.0</span> Legal bases</h2>
        <p>
          Where applicable law (such as the GDPR) requires it, we process
          personal data on the basis of your consent, our legitimate interest in
          operating and securing the Site, and our need to take steps at your
          request prior to entering an engagement.
        </p>

        <h2><span class="sec-no">§4.0</span> Sharing and disclosure</h2>
        <p>
          We share information only with service providers who help us operate
          the Site (for example, hosting and email providers), and only as needed
          for them to perform their services. We may also disclose information
          when required by law or to protect our rights. We do not share your
          information with advertisers.
        </p>

        <h2><span class="sec-no">§5.0</span> Data retention</h2>
        <p>
          We keep correspondence and project information only as long as needed
          for the purpose it was collected, to maintain our business records, or
          to meet legal requirements. When it is no longer needed, we delete or
          anonymize it.
        </p>

        <h2><span class="sec-no">§6.0</span> Your rights</h2>
        <p>
          Depending on where you live, you may have the right to access, correct,
          delete, or restrict the processing of your personal data, and to object
          to certain processing or request portability. To exercise any of these
          rights, contact us at the address below and we will respond within the
          time required by applicable law.
        </p>

        <h2><span class="sec-no">§7.0</span> Security</h2>
        <p>
          We use reasonable technical and organizational measures to protect
          personal data. No method of transmission or storage is completely
          secure, however, and we cannot guarantee absolute security.
        </p>

        <h2><span class="sec-no">§8.0</span> International transfers</h2>
        <p>
          As a remote-first firm, we may process information in countries other
          than your own. Where required, we rely on appropriate safeguards for
          such transfers.
        </p>

        <h2><span class="sec-no">§9.0</span> Changes to this policy</h2>
        <p>
          We may update this Privacy Policy from time to time. When we do, we
          will revise the "Effective" date above and, where appropriate, provide
          additional notice.
        </p>

        <h2><span class="sec-no">§10.0</span> Contact</h2>
        <p>
          For any privacy question or request, contact us at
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
  title: "Privacy Policy — Syndee Consult",
  meta: [
    {
      name: "description",
      content: "How Syndee Consult handles information collected through its website.",
    },
  ],
});
</script>
