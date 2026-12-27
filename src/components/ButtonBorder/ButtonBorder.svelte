<section>
  <div class="demo">
    <div class="card">Text in the card</div>
  </div>

  <div class="about">
    <h2 class="title">gradient border while center is transparent</h2>
    <div class="description">
      <p>Using border-clip for borders</p>
      Background is gracie abrams photshoot for
      <a
        href="https://www.theperfectmagazine.com/features/gracie-abrams-in-conversation-with-jennie"
      >
        theperfectMagazie
      </a>

      timing function from <a href="https://easingwizard.com/">Easing Wizard</a>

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
    max-height: 350px;

    background: url('./776351273_18620832001058378_509218276312989288_n.jpg');
    background-position-y: 15%;
    background-size: cover;
  }

  @property --angle {
    syntax: '<angle>';
    initial-value: -0deg;
    inherits: false;
  }
  @property --gradient-stop-1 {
    syntax: '<color>';
    initial-value: rgba(255, 255, 255, 0.3);
    inherits: false;
  }
  @property --gradient-stop-2 {
    syntax: '<color>';
    initial-value: white;
    inherits: false;
  }
  @property --gradient-stop-3 {
    syntax: '<color>';
    initial-value: rgba(255, 255, 255, 0.3);
    inherits: false;
  }

  .card {
    --transition:
      --gradient-stop-1 1s ease, --gradient-stop-2 0.5s ease-in-out, --gradient-stop-3 1s;

    --gradient-colour-1: var(--accent);
    --gradient-colour-2: white;
    --gradient-colour-2: var(--gradient-colour-1);

    --background-gradient: conic-gradient(
      from var(--angle),
      var(--gradient-stop-1) 40%,
      var(--gradient-stop-2),
      var(--gradient-stop-3) 60%
    );

    display: grid;
    place-items: center;
    color: hsl(from white h s l / 0.8);

    width: 200px;
    height: 280px;
    /* aspect-ratio: 1; */

    border-radius: calc(var(--radius) * 2);

    border: 4px dashed transparent;
    background: var(--background-gradient);
    background-origin: border-box;
    background-clip: border-area;

    backdrop-filter: blur(4px);
    cursor: pointer;

    animation: spin 1.8s cubic-bezier(0.546, 0.86, 0.344, 0.943) infinite;

    transition:
      color 1s,
      var(--transition),
      backdrop-filter 1.37s;
  }

  .card:hover {
    backdrop-filter: blur(8px);
    color: var(--accent);
    --gradient-stop-2: var(--gradient-colour-1);
  }
  .card:active {
    backdrop-filter: blur(2px);
    --gradient-stop-1: white;
    --gradient-stop-2: var(--gradient-colour-1);
    --gradient-stop-3: white;
  }

  @keyframes spin {
    to {
      --angle: 360deg;
    }
  }
</style>
