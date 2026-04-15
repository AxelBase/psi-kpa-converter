<script>
  import { base } from '$app/paths';
  import { fly, fade } from 'svelte/transition';

  let psi = '';
  let kpa = '';
  let precisionMode = false;

  const PSI_TO_KPA = 6.894757293168361;

  const getDecimals = () => (precisionMode ? 15 : 2);
  const isValidNumber = (val) => val !== '' && !isNaN(val);
  const format = (value) => value.toFixed(getDecimals());

  function updateFromPsi() {
    if (!isValidNumber(psi)) { kpa = ''; return; }
    kpa = format(Number(psi) * PSI_TO_KPA);
  }

  function updateFromKpa() {
    if (!isValidNumber(kpa)) { psi = ''; return; }
    psi = format(Number(kpa) / PSI_TO_KPA);
  }

  function togglePrecision() {
    precisionMode = !precisionMode;
    if (psi !== '') updateFromPsi();
    else if (kpa !== '') updateFromKpa();
  }

  function reset() { psi = ''; kpa = ''; }

  async function copyToClipboard(value, label) {
    if (!value) return;
    try {
      await navigator.clipboard.writeText(value);
      showToast(`${label} value copied!`);
    } catch { alert(`Failed to copy`); }
  }

  let toastMessage = '';
  let showToastNotification = false;

  function showToast(message) {
    toastMessage = message;
    showToastNotification = true;
    setTimeout(() => { showToastNotification = false; }, 2000);
  }
</script>

<svelte:head>
  <title>PSI to kPa Converter • Live 15-Decimal Precision</title>
  <meta name="description" content="Free, accurate, live PSI to kPa converter with bidirectional real-time updates. Supports 2-decimal and 15-decimal precision modes. 100% client-side, no data collection." />
  <meta name="keywords" content="PSI to kPa, PSI converter, kPa converter, pressure converter, pressure unit conversion, accurate conversion" />
  
  <!-- Google Search Console / SEO Meta Tags -->
  <meta property="og:title" content="PSI to kPa Converter • Live Bidirectional with 15 Decimal Precision" />
  <meta property="og:description" content="Instant, highly accurate PSI ↔ kPa conversion tool. Live updates, precision mode up to 15 decimals, and one-click copy. Completely private and free." />
  <meta property="og:url" content="{base}/" />
  <meta property="og:type" content="website" />
  <meta name="twitter:card" content="summary_large_image" />
</svelte:head>

<div class="container py-5">
  <section id="converter" class="mb-5" in:fly={{ y: 30, duration: 800 }}>
    <div class="text-center mb-5">
      <h1 class="display-5 fw-bold mb-3" style="color: var(--brand-red)">
        PSI <span style="color: #ccc">↔</span> kPa Converter
      </h1>
      <p class="text-muted mx-auto" style="max-width: 600px;">
        High-precision pressure conversion with a smooth, bubbly interface.
      </p>
    </div>

    <div class="row justify-content-center">
      <div class="col-12 col-md-8 col-lg-5">
        <div class="converter-card shadow-lg p-4 p-md-5">
          <div class="d-flex justify-content-end mb-4">
            <button 
              class="precision-toggle {precisionMode ? 'active' : ''}" 
              on:click={togglePrecision}
            >
              {precisionMode ? '15 Decimals Active' : 'Enable 15 Decimals'}
            </button>
          </div>

          <div class="mb-4">
            <!-- svelte-ignore a11y_label_has_associated_control -->
            <label class="form-label fw-bold small text-uppercase opacity-75">PSI (Pounds / Sq. Inch)</label>
            <div class="input-container">
              <input type="number" bind:value={psi} on:input={updateFromPsi} placeholder="0.00" />
              {#if psi}<button on:click={() => copyToClipboard(psi, 'PSI')}>Copy</button>{/if}
            </div>
          </div>

          <div class="text-center my-4">
            <div class="bubbly-icon">⇅</div>
          </div>

          <div class="mb-4">
            <!-- svelte-ignore a11y_label_has_associated_control -->
            <label class="form-label fw-bold small text-uppercase opacity-75">kPa (Kilopascals)</label>
            <div class="input-container">
              <input type="number" bind:value={kpa} on:input={updateFromKpa} placeholder="0.00" />
              {#if kpa}<button on:click={() => copyToClipboard(kpa, 'kPa')}>Copy</button>{/if}
            </div>
          </div>

          <div class="text-center">
            <button class="reset-btn" on:click={reset}>Reset Fields</button>
          </div>
        </div>
      </div>
    </div>
  </section>

<!-- ==================== ABOUT SECTION ==================== -->
<section id="about" class="py-5 text-center border-top border-bottom my-5">
  <div class="container">
    <h2 class="fw-bold display-5 mb-4" style="color: var(--brand-green)">About This Tool</h2>
    
    <div class="mx-auto" style="max-width: 780px;">
      <p class="lead text-muted mb-4">
        The PSI to kPa Converter is a fast, precise, and completely private web utility designed for engineers, technicians, mechanics, and professionals who need reliable pressure unit conversion.
      </p>
      
      <p>
        Built as a 100% client-side application, every calculation happens directly in your browser using the exact conversion factor <strong>1 PSI = 6.894757293168361 kPa</strong>. This high-precision constant ensures results remain mathematically accurate even when carried through multiple steps or used in sensitive engineering work.
      </p>
      
      <p>
        Unlike server-based converters that send your data across the internet, this tool never transmits any values you enter. Your inputs stay on your device at all times, making it ideal for industrial, laboratory, or any privacy-conscious environment. The interface supports live bidirectional conversion — type in PSI and kPa updates instantly, or vice versa — eliminating the need for manual “Calculate” buttons.
      </p>
      
      <p>
        Two precision modes give you flexibility. The default 2-decimal mode provides clean, easy-to-read results perfect for everyday maintenance, tire pressure checks, and general field work. When maximum accuracy is required — such as calibration, scientific reporting, or detailed technical documentation — simply enable <strong>Precision Mode</strong> to display results to 15 decimal places, including trailing zeros.
      </p>
      
      <p>
        Additional features include one-click copy buttons for both fields and a clean reset function. The entire experience is designed to be fast, intuitive, and frustration-free, whether you are working on a desktop, tablet, or mobile device in the field.
      </p>
      
      <p class="mt-4 fw-semibold">
        This converter reflects our commitment to delivering industrial-grade accuracy combined with modern usability and uncompromising privacy.
      </p>
    </div>
  </div>
</section>

<!-- ==================== HOW TO USE SECTION ==================== -->
<section id="how-to-use" class="py-5">
  <div class="container">
    <h2 class="fw-bold text-center display-5 mb-5" style="color: var(--brand-green)">How To Use</h2>
    
    <div class="row g-4 text-center">
      <div class="col-md-4">
        <div class="p-4 bg-white rounded-4 shadow-sm h-100">
          <div class="fs-1 mb-3 text-success fw-bold">1</div>
          <h5 class="fw-semibold mb-3">Enter Your Value</h5>
          <p class="text-muted">
            Simply type a number into either the <strong>PSI</strong> or <strong>kPa</strong> field. The converter instantly updates the opposite field in real time as you type. No button press is required.
          </p>
        </div>
      </div>
      
      <div class="col-md-4">
        <div class="p-4 bg-white rounded-4 shadow-sm h-100">
          <div class="fs-1 mb-3 text-success fw-bold">2</div>
          <h5 class="fw-semibold mb-3">Choose Precision Level</h5>
          <p class="text-muted">
            Use the default <strong>2-decimal mode</strong> for everyday tasks. Toggle <strong>Precision Mode</strong> to switch to full <strong>15 decimal places</strong> when you need maximum accuracy for calibration, reports, or technical calculations. The values update immediately.
          </p>
        </div>
      </div>
      
      <div class="col-md-4">
        <div class="p-4 bg-white rounded-4 shadow-sm h-100">
          <div class="fs-1 mb-3 text-success fw-bold">3</div>
          <h5 class="fw-semibold mb-3">Copy and Reset</h5>
          <p class="text-muted">
            Click the <strong>Copy</strong> button next to any field to instantly copy the exact displayed value to your clipboard. Use the <strong>Reset</strong> button to clear both fields and start fresh. All actions are fast and keyboard-friendly.
          </p>
        </div>
      </div>
    </div>

    <div class="text-center mt-5">
      <p class="text-muted mx-auto" style="max-width: 650px;">
        The tool works completely offline after the initial page load. No account, no data sharing, and no internet connection is required for conversion.
      </p>
    </div>
  </div>
</section>

<!-- ==================== FAQ SECTION ==================== -->
<section id="faq" class="py-5 mb-5 bg-white rounded-5 p-5 shadow-sm">
  <div class="container">
    <h2 class="fw-bold text-center display-5 mb-5" style="color: var(--brand-green)">Frequently Asked Questions</h2>
    
    <div class="row justify-content-center">
      <div class="col-lg-9">
        
        <div class="mb-5">
          <h5 class="fw-bold mb-3">Is this converter really free to use?</h5>
          <p class="text-muted">
            Yes, the PSI to kPa Converter is completely free with no hidden limits, no advertisements, and no registration required. It is developed as a public utility to help professionals and hobbyists with accurate pressure conversions.
          </p>
        </div>

        <div class="mb-5">
          <h5 class="fw-bold mb-3">What makes this converter more accurate than others?</h5>
          <p class="text-muted">
            We use the exact mathematical constant <strong>1 PSI = 6.894757293168361 kPa</strong> for all calculations. Combined with high-precision JavaScript math and the ability to display up to 15 decimal places, the tool delivers results with sub-atomic level fidelity suitable for engineering and scientific work.
          </p>
        </div>

        <div class="mb-5">
          <h5 class="fw-bold mb-3">How does the live bidirectional conversion work?</h5>
          <p class="text-muted">
            As soon as you type in one field, the other field updates instantly. There is no “Convert” button. This real-time behavior saves time and reduces errors, especially when comparing gauge readings or verifying specifications quickly.
          </p>
        </div>

        <div class="mb-5">
          <h5 class="fw-bold mb-3">Can I use the 15-decimal precision mode for official work?</h5>
          <p class="text-muted">
            Yes. Precision Mode shows the full calculated result to 15 decimal places, including trailing zeros. It is ideal for calibration records, laboratory reports, and any situation where maximum numerical accuracy is required. Always verify critical applications with certified equipment.
          </p>
        </div>

        <div class="mb-5">
          <h5 class="fw-bold mb-3">Is my data private when using this tool?</h5>
          <p class="text-muted">
            Absolutely. The converter is 100% client-side and stateless. No values you enter are sent to any server, stored, or tracked. Your privacy is fully protected by design.
          </p>
        </div>

        <div class="mb-5">
          <h5 class="fw-bold mb-3">Does the tool work offline?</h5>
          <p class="text-muted">
            Yes. After the page loads once, the entire converter works offline. No internet connection is needed for conversions, precision switching, or copying results.
          </p>
        </div>

      </div>
    </div>
  </div>
</section></div>

{#if showToastNotification}
  <div class="toast-popup" transition:fade>
    {toastMessage}
  </div>
{/if}

<style>
  .converter-card {
    background: white;
    border-radius: 40px;
    border: 1px solid rgba(0,0,0,0.05);
  }

  .precision-toggle {
    border: 2px solid var(--brand-red);
    background: transparent;
    color: var(--brand-red);
    border-radius: 50px;
    padding: 5px 15px;
    font-size: 0.8rem;
    font-weight: 600;
    transition: var(--smooth-transition);
  }

  .precision-toggle.active {
    background: var(--brand-red);
    color: white;
  }

  .input-container {
    display: flex;
    background: #fdfdfd;
    border: 2px solid #eee;
    border-radius: 20px;
    padding: 10px 15px;
    transition: var(--smooth-transition);
  }

  .input-container:focus-within {
    border-color: var(--brand-red);
    box-shadow: 0 0 15px rgba(65, 34, 39, 0.1);
  }

  .input-container input {
    border: none;
    background: transparent;
    flex-grow: 1;
    font-size: 1.5rem;
    font-weight: 600;
    color: var(--brand-red);
    outline: none;
    width: 100%;
  }

  .input-container button {
    border: none;
    background: var(--brand-red-light);
    color: var(--brand-red);
    border-radius: 12px;
    padding: 0 15px;
    font-weight: 600;
    font-size: 0.8rem;
  }

  .bubbly-icon {
    width: 50px;
    height: 50px;
    background: var(--brand-red);
    color: white;
    border-radius: 50%;
    display: inline-flex;
    align-items: center;
    justify-content: center;
    font-size: 1.5rem;
    box-shadow: 0 5px 15px rgba(65, 34, 39, 0.3);
  }

  .reset-btn {
    background: #eee;
    border: none;
    color: #666;
    padding: 10px 30px;
    border-radius: 50px;
    font-weight: 600;
    transition: var(--smooth-transition);
  }

  .reset-btn:hover {
    background: #444;
    color: white;
  }

  .toast-popup {
    position: fixed;
    bottom: 90px;
    left: 50%;
    transform: translateX(-50%);
    background: var(--brand-red);
    color: white;
    padding: 12px 25px;
    border-radius: 50px;
    font-weight: 600;
    box-shadow: 0 5px 20px rgba(0,0,0,0.2);
    z-index: 2000;
  }
</style>