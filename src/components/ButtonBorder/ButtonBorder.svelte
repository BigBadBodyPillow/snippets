<section>
  <div class="demo">
    <button aria-label=".button"></button>
  </div>

  <div class="about">
    <h2 class="title">Button Border</h2>
    <div class="description">
      <p>Using border-clip for borders</p>
      Background is gracie abrams photshoot for
      <a
        href="https://www.theperfectmagazine.com/features/gracie-abrams-in-conversation-with-jennie"
      >
        theperfectMagazie
      </a>

      <br />
      <br />

      <a href="https://caniuse.com/mdn-css_properties_background-clip_border-area">Support</a>

      TODO remove before and add the text to html instead of pseudo content
    </div>
  </div>
</section>

<style>
  section {
    max-height: 800px;
    width: 100%;
    background-color: var(--section-bg);
    padding: var(--spacing-16);
    margin-bottom: var(--spacing-32);
  }

  .demo {
    display: grid;
    place-items: center;

    width: 100%;
    aspect-ratio: 16/9;
    max-height: 250px;

    background: url('./776351273_18620832001058378_509218276312989288_n.jpg');
    background-position-y: 18%;
    background-size: cover;
  }

  @property --angle {
    syntax: '<angle>';
    initial-value: 0deg;
    inherits: false;
  }
  @property --gradient-colour-1 {
    syntax: '<color>';
    initial-value: white;
    inherits: false;
  }
  @property --gradient-colour-2 {
    syntax: '<color>';
    initial-value: oklch(63.064% 0.25488 23.602);
    inherits: false;
  }
  @property --gradient-colour-3 {
    syntax: '<color>';
    initial-value: white;
    inherits: false;
  }

  button {
    --transition:
      --gradient-colour-1 1.33s ease, --gradient-colour-2 0.66s ease, --gradient-colour-3 1s ease;
    --background-gradient: conic-gradient(
      from var(--angle),
      var(--gradient-colour-1) 40%,
      var(--gradient-colour-2),
      var(--gradient-colour-3) 60%
    );

    padding: 1rem 2rem;
    border-radius: var(--radius);
    font-family: var(--font-space-grotesk);
    text-transform: lowercase;

    border: 2px solid transparent;
    background: var(--background-gradient);
    background-origin: border-box;
    background-clip: border-area;

    backdrop-filter: blur(1px);
    cursor: pointer;

    animation: spin 1.33s linear infinite;

    transition: var(--transition);
  }
  button::before {
    content: '.button';
    background-image: var(--background-gradient);

    -webkit-background-clip: text;
    background-clip: text;
    color: white;

    animation: inherit;
    transition:
      var(--transition),
      color 1s ease;
  }

  button:hover,
  button:focus-visible,
  button:hover::before {
    --gradient-colour-1: var(--accent);
    --gradient-colour-2: white;
    --gradient-colour-3: var(--accent);
  }
  button:hover::before {
    color: var(--accent);
  }
  button:active {
    --gradient-colour-1: white;
    --gradient-colour-2: var(--accent);
    --gradient-colour-3: white;
  }
  button:active::before {
    color: white;
    background: none;
    --transition: none;
  }

  @keyframes spin {
    to {
      --angle: 360deg;
    }
  }
</style>
