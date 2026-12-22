<script lang="ts">
  const buttonColors = ['#fef26a', '#fe8462', '#ff70cb', '#d270ff', '#743ad5', '#709df8'];
  let active: number = $state(0);
  let buttonBackground = $state('hsl(0, 0%, 17%)');

  function randomizeBackground() {
    buttonBackground = buttonColors[Math.floor(Math.random() * buttonColors.length)];
  }
</script>

<section>
  <div class="demo" class:active>
    <button
      type="button"
      onmouseup={randomizeBackground}
      style:--button-background={buttonBackground}
      onclick={() => {
        active += 1;
      }}
    >
      Random
      {#key active}
        <span class="particles" aria-hidden="true">
          {#each { length: 8 }}
            <span></span>
          {/each}
        </span>
      {/key}
    </button>
  </div>

  <div class="about">
    <h2 class="title">Random</h2>
    <div class="description">
      <p>using css random function, border shape too but thats not the purpose for this</p>

      <br />
      <p>Background uses <a href="https://caniuse.com/wf-function">@function</a></p>
    </div>
  </div>
</section>

<style>
  section {
    --button-background: hsl(0, 0%, 17%);
    --hue: random(0, 360);

    width: 100%;
    overflow: hidden;
    padding: var(--spacing-16);
    margin-bottom: var(--spacing-32);
    background-color: var(--section-bg);
  }
  .demo {
    --grid-size: 40px;

    width: 100%;
    padding-block: 10rem;
    display: grid;
    place-items: center;
    overflow: hidden;
    border: 1px solid hsl(from var(--text) h s l / 0.066);
  }

  @function --lowerOpacity(--color <color>) returns <color> {
    result: oklch(from var(--color) l c h / 0.2);
  }

  /* separate so i can collapse it */
  .demo {
    background-image:
      repeating-linear-gradient(
        45deg,
        --lowerOpacity(#fef26a) calc(0 * var(--grid-size)) calc((0 * var(--grid-size)) + 1px),
        transparent calc((0 * var(--grid-size)) + 1px) calc(1 * var(--grid-size)),
        --lowerOpacity(#fe8462) calc(1 * var(--grid-size)) calc((1 * var(--grid-size)) + 1px),
        transparent calc((1 * var(--grid-size)) + 1px) calc(2 * var(--grid-size)),
        --lowerOpacity(#ff70cb) calc(2 * var(--grid-size)) calc((2 * var(--grid-size)) + 1px),
        transparent calc((2 * var(--grid-size)) + 1px) calc(3 * var(--grid-size)),
        --lowerOpacity(#d270ff) calc(3 * var(--grid-size)) calc((3 * var(--grid-size)) + 1px),
        transparent calc((3 * var(--grid-size)) + 1px) calc(4 * var(--grid-size)),
        --lowerOpacity(#743ad5) calc(4 * var(--grid-size)) calc((4 * var(--grid-size)) + 1px),
        transparent calc((4 * var(--grid-size)) + 1px) calc(5 * var(--grid-size)),
        --lowerOpacity(#709df8) calc(5 * var(--grid-size)) calc((5 * var(--grid-size)) + 1px),
        transparent calc((5 * var(--grid-size)) + 1px) calc(6 * var(--grid-size)),
        --lowerOpacity(#5bffbd) calc(6 * var(--grid-size)) calc((6 * var(--grid-size)) + 1px),
        transparent calc((6 * var(--grid-size)) + 1px) calc(7 * var(--grid-size)),
        --lowerOpacity(#709df8) calc(7 * var(--grid-size)) calc((7 * var(--grid-size)) + 1px),
        transparent calc((7 * var(--grid-size)) + 1px) calc(8 * var(--grid-size)),
        --lowerOpacity(#743ad5) calc(8 * var(--grid-size)) calc((8 * var(--grid-size)) + 1px),
        transparent calc((8 * var(--grid-size)) + 1px) calc(9 * var(--grid-size)),
        --lowerOpacity(#d270ff) calc(9 * var(--grid-size)) calc((9 * var(--grid-size)) + 1px),
        transparent calc((9 * var(--grid-size)) + 1px) calc(10 * var(--grid-size)),
        --lowerOpacity(#ff70cb) calc(10 * var(--grid-size)) calc((10 * var(--grid-size)) + 1px),
        transparent calc((10 * var(--grid-size)) + 1px) calc(11 * var(--grid-size)),
        --lowerOpacity(#fe8462) calc(11 * var(--grid-size)) calc((11 * var(--grid-size)) + 1px),
        transparent calc((11 * var(--grid-size)) + 1px) calc(12 * var(--grid-size))
      ),
      repeating-linear-gradient(
        135deg,
        --lowerOpacity(#fef26a) calc(0 * var(--grid-size)) calc((0 * var(--grid-size)) + 1px),
        transparent calc((0 * var(--grid-size)) + 1px) calc(1 * var(--grid-size)),
        --lowerOpacity(#fe8462) calc(1 * var(--grid-size)) calc((1 * var(--grid-size)) + 1px),
        transparent calc((1 * var(--grid-size)) + 1px) calc(2 * var(--grid-size)),
        --lowerOpacity(#ff70cb) calc(2 * var(--grid-size)) calc((2 * var(--grid-size)) + 1px),
        transparent calc((2 * var(--grid-size)) + 1px) calc(3 * var(--grid-size)),
        --lowerOpacity(#d270ff) calc(3 * var(--grid-size)) calc((3 * var(--grid-size)) + 1px),
        transparent calc((3 * var(--grid-size)) + 1px) calc(4 * var(--grid-size)),
        --lowerOpacity(#743ad5) calc(4 * var(--grid-size)) calc((4 * var(--grid-size)) + 1px),
        transparent calc((4 * var(--grid-size)) + 1px) calc(5 * var(--grid-size)),
        --lowerOpacity(#709df8) calc(5 * var(--grid-size)) calc((5 * var(--grid-size)) + 1px),
        transparent calc((5 * var(--grid-size)) + 1px) calc(6 * var(--grid-size)),
        --lowerOpacity(#5bffbd) calc(6 * var(--grid-size)) calc((6 * var(--grid-size)) + 1px),
        transparent calc((6 * var(--grid-size)) + 1px) calc(7 * var(--grid-size)),
        --lowerOpacity(#709df8) calc(7 * var(--grid-size)) calc((7 * var(--grid-size)) + 1px),
        transparent calc((7 * var(--grid-size)) + 1px) calc(8 * var(--grid-size)),
        --lowerOpacity(#743ad5) calc(8 * var(--grid-size)) calc((8 * var(--grid-size)) + 1px),
        transparent calc((8 * var(--grid-size)) + 1px) calc(9 * var(--grid-size)),
        --lowerOpacity(#d270ff) calc(9 * var(--grid-size)) calc((9 * var(--grid-size)) + 1px),
        transparent calc((9 * var(--grid-size)) + 1px) calc(10 * var(--grid-size)),
        --lowerOpacity(#ff70cb) calc(10 * var(--grid-size)) calc((10 * var(--grid-size)) + 1px),
        transparent calc((10 * var(--grid-size)) + 1px) calc(11 * var(--grid-size)),
        --lowerOpacity(#fe8462) calc(11 * var(--grid-size)) calc((11 * var(--grid-size)) + 1px),
        transparent calc((11 * var(--grid-size)) + 1px) calc(12 * var(--grid-size))
      );
  }

  button {
    --button-color: hsl(from var(--button-background) h calc(s - 20) calc(l + 60));

    position: relative;

    font-family: var(--font-space-grotesk);
    background: var(--button-background);
    padding: 1.5rem 2rem;

    color: contrast-color(var(--button-background));
    /* color: hsl(from var(--button-color) h s l / 0.33); */
    border: 2px solid hsl(from var(--button-color) h s l / 0.33);
    border-radius: var(--radius);
    @supports (corner-shape: squircle) {
      corner-shape: squircle;
      border-radius: 25px;
    }

    cursor: pointer;

    transition: transform 0.1s ease;
  }

  button:hover {
    --button-color: hsl(from var(--button-background) h calc(s - 20) calc(l - 46));
    /* border-color: hsl(from var(--button-color) h s l / 0.66); */
  }

  button:active {
    transform: scale(0.98);
  }

  .particles,
  .particles span {
    position: absolute;
    inset: 50%;
    pointer-events: none;
  }

  .particles span {
    width: 0.88rem;
    height: 0.88rem;

    border-radius: var(--radius);
    @supports (corner-shape: squircle) {
      corner-shape: squircle;
      border-radius: 25px;
    }

    background-color: hsl(var(--hue) 78% 66%);
    box-shadow: 0 0 1rem hsl(var(--hue) 78% 66% / 0.55);

    transform: translate(-50%, -50%);
    opacity: 0;
  }

  .active .particles span {
    animation: pop 1s cubic-bezier(0.16, 1, 0.3, 1) both;
  }

  @keyframes pop {
    45% {
      opacity: 1;
      transform: translate(random(-140px, 140px), random(-130px, 90px)) scale(random(1, 1.2));
    }
    100% {
      transform: translate(random(-190px, 190px), random(-170px, 150px)) scale(random(0.1, 0.3));
      opacity: 0;
    }
  }

  @media (prefers-reduced-motion: reduce) {
    button {
      transition: none;
    }

    .active .particles span {
      animation-duration: 1ms;
    }
  }
</style>
