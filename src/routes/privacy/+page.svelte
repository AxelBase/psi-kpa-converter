<!-- src/routes/privacy/+page.svelte -->
<script lang="ts">
  import { base } from '$app/paths';
</script>

<svelte:head>
  <title>Privacy Policy | PSI to kPa Converter</title>
  <meta name="description" content="Learn how the PSI to kPa Converter protects your privacy with a complete no-data-collection approach." />
  <meta property="og:title" content="Privacy Policy | PSI to kPa Converter" />
  <meta property="og:description" content="Learn how the PSI to kPa Converter protects your privacy with a complete no-data-collection approach." />
  <meta property="og:url" content="{base}/privacy" />
  <meta property="og:type" content="article" />
  <meta name="twitter:card" content="summary_large_image" />
</svelte:head>

<div class="container py-5 post-layout">
  <div class="breadcrumbs">
    <a href="{base}/">Home</a>
    <span>/</span>
    <p>Privacy Policy</p>
  </div>

  <article class="prose">
    <h1>Privacy Policy</h1>

    <p class="post-meta">Effective Date: April 15, 2026</p>

    <h2>1. Introduction</h2>
    <p>Welcome to the <strong>PSI to kPa Converter</strong>, a simple, client-side web utility. This Privacy Policy explains our practices regarding any information related to your use of the tool. We are strongly committed to user privacy and operate on a strict <strong>privacy-first principle</strong>.</p>

    <p>Because this converter runs entirely in your browser, <strong>we do not collect, store, transmit, or process any personal data</strong>. All calculations happen locally on your device. This policy is provided for full transparency.</p>

    <h2>2. Information We Do Not Collect</h2>
    <p>The PSI to kPa Converter is designed to function without gathering any user information. Specifically, we do not collect:</p>
    <ul>
      <li><strong>Personal Identifiable Information (PII)</strong> — names, email addresses, or any contact details.</li>
      <li><strong>Usage Data</strong> — IP addresses, browser type, device information, or location data.</li>
      <li><strong>Input Data</strong> — any PSI or kPa values you enter are processed locally and never sent to our servers.</li>
      <li><strong>Analytics or Tracking Data</strong> — we use no analytics tools, cookies, or tracking pixels.</li>
    </ul>
    <p>All operations occur <strong>client-side only</strong>. Your entered values remain on your device at all times.</p>

    <h2>3. How the Tool Works</h2>
    <p>When you use the converter:</p>
    <ul>
      <li>You type values into the PSI or kPa fields.</li>
      <li>Live bidirectional conversion happens instantly using JavaScript running in your browser.</li>
      <li>No data is transmitted over the internet.</li>
      <li>Copying results uses your browser’s native clipboard functionality.</li>
    </ul>
    <p>The tool may use temporary browser memory during your session, but this data is cleared when you close the tab or refresh the page. We implement <strong>no persistent storage</strong>.</p>

    <h2>4. Third-Party Services</h2>
    <p>We do not integrate any third-party services that collect user data. The site uses Bootstrap via CDN for styling only. These external resources do not track or identify users.</p>

    <h2>5. Cookies and Tracking Technologies</h2>
    <p>The PSI to kPa Converter <strong>does not use cookies</strong> or any tracking technologies. Your session is completely <strong>stateless</strong>.</p>

    <h2>6. Data Security</h2>
    <p>Although we collect no data, we recommend following good security practices:</p>
    <ul>
      <li>Use up-to-date browsers and operating systems.</li>
      <li>Avoid entering sensitive information if you are using a shared or public device.</li>
      <li>Clear your browser cache regularly if desired.</li>
    </ul>
    <p>We cannot be responsible for the security of data on your own device.</p>

    <h2>7. Children’s Privacy</h2>
    <p>This tool is intended for general audiences and is not directed at children under the age of 13. We do not knowingly collect information from children.</p>

    <h2>8. International Users</h2>
    <p>Since no personal data is collected, the tool is compliant by design with major privacy regulations including <strong>GDPR</strong>, <strong>CCPA</strong>, and similar laws worldwide.</p>

    <h2>9. Changes to This Policy</h2>
    <p>We may update this Privacy Policy occasionally. Any changes will be posted on this page with an updated effective date. Continued use of the tool after changes constitutes acceptance of the new policy.</p>

    <h2>10. Contact Us</h2>
    <p>If you have any questions about this Privacy Policy, please feel free to reach out via the contact information provided on the site.</p>

    <p class="italic-note">This Privacy Policy reflects our strong commitment to <strong>zero data collection</strong>. By using the PSI to kPa Converter, you acknowledge and agree to these practices.</p>
  </article>
</div>

<style>
  .post-layout {
    max-width: 800px;
    padding-top: 2rem;
    padding-bottom: 4rem;
  }

  .breadcrumbs {
    display: flex;
    align-items: center;
    gap: 0.5rem;
    margin-bottom: 1.5rem;
    font-size: 0.9rem;
    color: var(--text-secondary);
  }
  .breadcrumbs a {
    color: var(--brand-green);
  }
  .breadcrumbs a:hover {
    text-decoration: underline;
  }
  .breadcrumbs p {
    margin: 0;
  }

  .prose {
    line-height: 1.8;
  }

  .prose .post-meta {
    color: var(--text-secondary);
    font-size: 0.9rem;
    margin-bottom: 2rem;
    border-bottom: 1px solid var(--border-color);
    padding-bottom: 1rem;
  }

  .prose h1, .prose h2 {
    color: var(--brand-green);
  }

  .prose h1 {
    font-size: 2.5rem;
    margin-bottom: 0.5rem;
  }

  .prose h2 {
    margin-top: 2.5rem;
    border-bottom: 1px solid #eee;
    padding-bottom: 0.5rem;
  }

  .prose p {
    color: #333;
    margin-bottom: 1.25rem;
  }

  .prose ul {
    list-style-type: '→ ';
    padding-left: 1.5rem;
  }

  .prose ul li {
    padding-left: 0.5rem;
    margin-bottom: 0.5rem;
  }

  .prose .italic-note {
    font-style: italic;
    color: var(--text-secondary);
    text-align: center;
    margin-top: 3rem;
  }
</style>