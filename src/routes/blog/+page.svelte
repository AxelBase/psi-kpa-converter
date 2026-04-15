<script lang="ts">
  import { base } from '$app/paths';
  import { fly } from 'svelte/transition';

  const posts = [
    { 
      href: '/blog/posts/post1', 
      title: 'Understanding PSI and kPa Pressure Units', 
      description: 'Learn the fundamental differences between Pounds per Square Inch and Kilopascals, and why both units remain essential across global engineering and industrial applications.' 
    },
    { 
      href: '/blog/posts/post2', 
      title: 'The Exact Science Behind PSI to kPa Conversion', 
      description: 'Explore the precise mathematical relationship between PSI and kPa and how using a high-accuracy conversion factor ensures reliable results in technical calculations.' 
    },
    { 
      href: '/blog/posts/post3', 
      title: 'Why Live Bidirectional Conversion Matters', 
      description: 'Discover the advantages of real-time conversion that instantly updates the opposite field as you type, making pressure unit switching fast and intuitive for daily engineering tasks.'
    },
    { 
      href: '/blog/posts/post4', 
      title: 'Default 2-Decimal vs 15-Decimal Precision Modes', 
      description: 'A detailed look at choosing between standard 2-decimal precision for everyday use and full 15-decimal precision mode for applications requiring maximum accuracy.' 
    },
    { 
      href: '/blog/posts/post5', 
      title: 'Practical Applications of Accurate Pressure Conversion', 
      description: 'Real-world scenarios in automotive, hydraulics, pneumatics, HVAC, and industrial systems where correct PSI to kPa conversion directly impacts safety and performance.' 
    },
    { 
      href: '/blog/posts/post6', 
      title: 'Input Handling and User Experience in Pressure Tools', 
      description: 'How modern converters manage numeric input, prevent errors, and provide instant feedback while maintaining clean, responsive interfaces for professionals.' 
    },
    { 
      href: '/blog/posts/post7', 
      title: 'Copying Results and Workflow Efficiency', 
      description: 'Best practices for quickly copying converted values and integrating precise pressure data into reports, calculations, and documentation.' 
    }
  ];
</script>

<svelte:head>
  <title>Blog | PSI to kPa Converter Insights</title>
  <meta name="description" content="In-depth articles on pressure units, accurate PSI to kPa conversion, precision modes, and practical engineering applications." />
</svelte:head>

<div class="container py-5 blog-index">
  <header class="blog-header text-center" in:fly={{ y: -20, duration: 800 }}>
    <h1 class="display-5 fw-bold mb-3" style="color: var(--brand-red);">
      AxelBase Insights
    </h1>
    <p class="subtitle lead text-muted mx-auto" style="max-width: 720px;">
      Technical guides and industry updates on high-precision pressure conversion.
    </p>
  </header>

  <div class="posts-grid">
    {#each posts as post, i}
      <div in:fly={{ y: 30, duration: 600, delay: i * 100 }}>
        <a href="{base}{post.href}" class="card post-card h-100 text-decoration-none">
          <div class="card-body d-flex flex-column p-4">
            <h2 class="post-title card-title">{post.title}</h2>
            <p class="post-description card-text flex-grow-1">{post.description}</p>
            <div class="read-more mt-auto">
              <span>Read Article</span>
              <svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class="ms-2"><line x1="5" y1="12" x2="19" y2="12"></line><polyline points="12 5 19 12 12 19"></polyline></svg>
            </div>
          </div>
        </a>
      </div>
    {/each}
  </div>
</div>

<style>
  .blog-index {
    padding-top: 3rem;
    padding-bottom: 6rem;
  }

  .blog-header {
    margin-bottom: 4rem;
  }

  .subtitle {
    font-size: 1.1rem;
    line-height: 1.7;
    opacity: 0.8;
  }

  .posts-grid {
    display: grid;
    grid-template-columns: repeat(auto-fill, minmax(340px, 1fr));
    gap: 2rem;
  }

  .post-card {
    border: 1px solid rgba(0,0,0,0.05);
    border-radius: 30px; /* Bubbly look */
    background: #fff;
    transition: var(--smooth-transition);
    overflow: hidden;
  }

  .post-card:hover {
    transform: translateY(-8px) scale(1.02);
    box-shadow: 0 20px 40px rgba(65, 34, 39, 0.12);
    border-color: var(--brand-red-light);
  }

  .post-title {
    font-size: 1.35rem;
    font-weight: 700;
    color: var(--brand-red);
    margin-bottom: 1.2rem;
    line-height: 1.4;
  }

  .post-description {
    color: #666;
    font-size: 0.95rem;
    line-height: 1.6;
    margin-bottom: 2rem;
  }

  .read-more {
    color: var(--brand-red);
    font-weight: 700;
    display: flex;
    align-items: center;
    font-size: 0.9rem;
    text-transform: uppercase;
    letter-spacing: 0.5px;
    transition: var(--smooth-transition);
  }

  .post-card:hover .read-more {
    padding-left: 5px;
  }

  /* Responsive tweaks */
  @media (max-width: 768px) {
    .posts-grid {
      grid-template-columns: 1fr;
    }
  }
</style>