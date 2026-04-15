<!-- src/routes/terms/+page.svelte -->
<script lang="ts">
  import { base } from '$app/paths';
</script>

<svelte:head>
  <title>Terms and Conditions | PSI to kPa Converter</title>
  <meta name="description" content="Terms and Conditions for using the PSI to kPa Converter web utility." />
  <meta property="og:title" content="Terms and Conditions | PSI to kPa Converter" />
  <meta property="og:description" content="Terms and Conditions for using the PSI to kPa Converter web utility." />
  <meta property="og:url" content="{base}/terms" />
  <meta property="og:type" content="article" />
  <meta name="twitter:card" content="summary_large_image" />
</svelte:head>

<div class="container py-5 post-layout">
  <div class="breadcrumbs">
    <a href="{base}/">Home</a>
    <span>/</span>
    <p>Terms and Conditions</p>
  </div>

  <article class="prose">
    <h1>Terms and Conditions</h1>

    <p class="post-meta">Effective Date: April 15, 2026</p>

    <h2>1. Introduction</h2>
    <p>Welcome to the <strong>PSI to kPa Converter</strong>. These Terms and Conditions govern your use of this free, client-side web utility. By accessing or using the converter, you agree to be bound by these terms. If you do not agree, please do not use the tool.</p>

    <h2>2. Description of Service</h2>
    <p>The PSI to kPa Converter is a <strong>stateless, client-side</strong> web application that performs live bidirectional conversion between Pounds per Square Inch (PSI) and Kilopascals (kPa). All calculations occur locally in your browser. The tool offers both standard two-decimal and high-precision fifteen-decimal modes, along with copy functionality.</p>

    <h2>3. Acceptable Use</h2>
    <p>You agree to use the converter only for lawful purposes and in accordance with these terms. You must not:</p>
    <ul>
      <li>Attempt to reverse-engineer, modify, or redistribute the tool without permission.</li>
      <li>Use the converter in any way that could overload or interfere with its intended operation.</li>
      <li>Represent the tool as an official product of any company or government agency.</li>
    </ul>

    <h2>4. Accuracy Disclaimer</h2>
    <p>While we strive for mathematical precision using the exact conversion factor <strong>6.894757293168361</strong>, the tool is provided <strong>as is</strong>. Results should be verified for critical applications such as safety systems or laboratory work. We do not guarantee absolute accuracy for every possible use case and are not liable for any errors or damages arising from the use of converted values.</p>

    <h2>5. No Data Collection</h2>
    <p>As detailed in our <strong>Privacy Policy</strong>, the converter collects no personal data. All input remains on your device. By using the tool, you acknowledge and accept this no-data-collection model.</p>

    <h2>6. Intellectual Property</h2>
    <p>The design, layout, and code of the PSI to kPa Converter are protected by copyright. You may use the tool freely for personal and professional purposes, but you may not copy, modify, or redistribute the underlying code without explicit permission.</p>

    <h2>7. Limitation of Liability</h2>
    <p>To the fullest extent permitted by law, we shall not be liable for any indirect, incidental, special, or consequential damages arising from your use of the converter. This includes any loss of data, profit, or business opportunity, even if advised of the possibility of such damages.</p>

    <h2>8. Modifications to the Service</h2>
    <p>We reserve the right to modify, update, or discontinue the converter at any time without notice. Continued use after changes constitutes acceptance of the updated terms.</p>

    <h2>9. Governing Law</h2>
    <p>These Terms and Conditions are governed by the laws of the jurisdiction in which the site is hosted. Any disputes shall be resolved in the appropriate courts of that jurisdiction.</p>

    <h2>10. Contact Us</h2>
    <p>If you have questions about these Terms and Conditions, please contact us through the channels provided on the website.</p>

    <p class="italic-note">By using the <strong>PSI to kPa Converter</strong>, you agree to these Terms and Conditions and our Privacy Policy. Thank you for using a privacy-respecting tool.</p>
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