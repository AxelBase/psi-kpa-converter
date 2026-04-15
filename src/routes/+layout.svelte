<script lang="ts">
  import "../app.css";
  import { base } from '$app/paths';
  import { fly, fade } from 'svelte/transition';
  
  const currentYear = new Date().getFullYear();
  let isDropdownOpen = false;
  
  function toggleDropdown() { isDropdownOpen = !isDropdownOpen; }
  function closeDropdown() { isDropdownOpen = false; }
  
  function clickOutside(node: HTMLElement) {
    const handleClick = (event: MouseEvent) => {
      if (node && !node.contains(event.target as Node)) {
        node.dispatchEvent(new CustomEvent('click_outside'));
      }
    };
    document.addEventListener('click', handleClick, true);
    return {
      destroy() { document.removeEventListener('click', handleClick, true); }
    };
  }
</script>

<header class="custom-navbar fixed-top shadow-sm">
  <nav class="container d-flex align-items-center py-2">
    <a href="{base}/" class="d-flex align-items-center text-decoration-none me-4">
      <img src="{base}/AxelLab-Logo.ico" alt="Logo" style="height: 35px;" class="me-2" />
      <span class="brand-text fw-bold fs-4">AxelBase</span>
    </a>

    <div class="position-relative me-auto" use:clickOutside on:click_outside={closeDropdown}>
      <button 
        class="bmac-button d-flex align-items-center gap-2"
        on:click={toggleDropdown}
      >
        <svg xmlns="http://www.w3.org/2000/svg" width="18" height="18" viewBox="0 0 24 24" fill="currentColor">
          <path d="M2,21V19H20V21H2M20,8V5H4V8H20M20,10H4V13C4,14.38 4.5,15.63 5.31,16.58L11.64,19H12.36L18.69,16.58C19.5,15.63 20,14.38 20,13V10M16,2H8V4H16V2Z" />
        </svg>
        <span class="d-none d-md-inline">Buy me a Coffee</span>
      </button>

      {#if isDropdownOpen}
        <div class="bmac-dropdown" transition:fly={{ y: -10, duration: 300 }}>
          <a href="https://buymeacoffee.com/axelbase" target="_blank" on:click={closeDropdown}>
            <span class="amount">$3</span> <span>One Coffee</span>
          </a>
          <a href="https://buymeacoffee.com/axelbase" target="_blank" on:click={closeDropdown}>
            <span class="amount">$5</span> <span>Two Coffees</span>
          </a>
          <a href="https://buymeacoffee.com/axelbase" target="_blank" on:click={closeDropdown}>
            <span class="amount">$10</span> <span>Three Coffees</span>
          </a>
          <a href="https://buymeacoffee.com/axelbase" target="_blank" on:click={closeDropdown} class="custom-amount">
            Custom Amount
          </a>
          <a href="bitcoin:bc1q3p0e6vt492m4w4fpz5m2cl4zcfuqqkgaj6myc9" on:click={closeDropdown} class="custom-amount crypto">
            Buy via Crypto
          </a>
        </div>
      {/if}
    </div>

    <ul class="d-none d-lg-flex align-items-center gap-4 m-0 list-unstyled">
      <li><a class="nav-link-fancy" href="{base}/">Home</a></li>
      <li><a class="nav-link-fancy" href="{base}/#about">About</a></li>
      <li><a class="nav-link-fancy" href="{base}/#how-to-use">How to Use</a></li>
      <li><a class="nav-link-fancy" href="{base}/#faq">FAQ</a></li>
      <li><a class="nav-link-fancy" href="{base}/blog">Blog</a></li>
    </ul>
  </nav>
</header>

<main>
  <slot />
</main>

<footer class="relative py-3 bg-white border-top shadow-lg">
  <div class="container d-flex flex-column flex-md-row justify-content-between align-items-center text-muted small">
    <p class="m-0 fw-medium">© {currentYear} AxelBase PSI to kPa Converter</p>
    <div class="d-flex gap-4">
      <a href="{base}/privacy" class="footer-link">Privacy Policy</a>
      <a href="{base}/terms" class="footer-link">Terms & Conditions</a>
    </div>
  </div>
</footer>

<style>
  .custom-navbar {
    background: rgba(255, 255, 255, 0.9);
    backdrop-filter: blur(10px);
    height: 70px;
    z-index: 1050;
  }

  .brand-text {
    color: var(--brand-red);
    letter-spacing: -0.5px;
  }

  .nav-link-fancy {
    color: #555;
    font-weight: 600;
    text-decoration: none;
    transition: var(--smooth-transition);
    position: relative;
  }

  .nav-link-fancy:hover {
    color: var(--brand-red);
    transform: translateY(-2px);
  }

  .bmac-button {
    background: var(--brand-red);
    color: white;
    border: none;
    padding: 8px 20px;
    border-radius: var(--bubbly-radius);
    font-weight: 600;
    font-size: 0.9rem;
    transition: var(--smooth-transition);
    box-shadow: 0 4px 15px rgba(65, 34, 39, 0.2);
  }

  .bmac-button:hover {
    background: var(--brand-red-hover);
    transform: scale(1.05);
    box-shadow: 0 6px 20px rgba(65, 34, 39, 0.3);
  }

  .bmac-dropdown {
    position: absolute;
    top: 50px;
    left: 0;
    width: 220px;
    background: white;
    border-radius: 20px;
    box-shadow: 0 10px 30px rgba(0,0,0,0.15);
    overflow: hidden;
    border: 1px solid #eee;
    z-index: 2000;
  }

  .bmac-dropdown a {
    display: flex;
    justify-content: space-between;
    padding: 12px 20px;
    color: #444;
    text-decoration: none;
    font-weight: 500;
    transition: background 0.2s;
  }

  .bmac-dropdown a:hover {
    background: var(--brand-red-light);
    color: var(--brand-red);
  }

  .amount {
    color: var(--brand-red);
    font-weight: 700;
  }

  .custom-amount {
    border-top: 1px solid #eee;
    font-size: 0.85rem;
    justify-content: center !important;
  }

  .footer-link {
    text-decoration: none;
    color: #777;
    transition: color 0.2s;
  }

  .footer-link:hover {
    color: var(--brand-red);
  }
</style>