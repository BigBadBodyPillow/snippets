<script lang="ts">
  let active = $state(0);
</script>

<section>
  <div class="demo" class:active>
    <button
      type="button"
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
    <p class="description">Description</p>
  </div>
</section>

<style>
  section {
    --button-background: hsl(323, 47%, 15%);
    --button-color: hsl(from var(--button-background) h calc(s - 20) calc(l + 60));
    --hue: random(0, 360);

    width: 100%;
    overflow: hidden;
    padding: var(--spacing-16);
    margin-bottom: var(--spacing-32);
    background-color: var(--section-bg);
  }

  .demo {
    width: 100%;
    padding-block: 10rem;
    display: grid;
    place-items: center;
    overflow: hidden;
    border: 1px solid hsl(from var(--text) h s l / 0.066);

    background:
      repeating-linear-gradient(
        45deg,
        transparent 0,
        transparent 39px,
        hsl(from var(--text) h s l / 0.033) 40px
      ),
      repeating-linear-gradient(
        135deg,
        transparent 0,
        transparent 39px,
        hsl(from var(--text) h s l / 0.033) 40px
      );
  }

  button {
    position: relative;

    font-family: var(--font-space-grotesk);
    color: var(--button-color);
    background: var(--button-background);
    padding: 1.5rem 2rem;

    border: 1px solid hsl(from var(--button-color) h s l / 0.33);
    border-radius: 20px;
    @supports (corner-shape: squircle) {
      corner-shape: squircle;
      border-radius: 25px;
    }

    cursor: pointer;

    transition:
      transform 10ms ease,
      color 0.2 ease,
      border-color 0.2 ease;
  }

  button:hover {
    --button-color: hsl(from var(--button-background) h calc(s - 20) calc(l + 66));
    border-color: hsl(from var(--button-color) h s l / 0.66);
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

    border-radius: 20px;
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
