<section>
  <div class="demo">
    <button>
      Button
      <span></span>
      <span></span>
      <span></span>
      <span></span>
      <span></span>
      <span></span>
      <span></span>
      <span></span>
      <span></span>
      <span></span>
      <span></span>
      <span></span>
    </button>
  </div>

  <div class="about">
    <h2 class="title">Random</h2>
    <p class="description">Description</p>
  </div>
</section>

<style>
  section {
    --button-background: rgb(58, 21, 44);
    max-height: 800px;
    width: 100%;
    background-color: var(--section-bg);
    padding: var(--spacing-16);
    margin-bottom: var(--spacing-32);
  }

  .demo {
    width: 100%;
    padding-block: 5rem;
    /* aspect-ratio: 16/9; */
    display: grid;
    place-items: center;
  }

  button {
    position: relative;

    padding: 1rem 2rem;

    background-color: var(--button-background);
    border: 4px solid rgba(255, 255, 255, 0.1);
    /* color: var(--text); */
    color: hsl(from var(--button-background) h calc(s - 25) calc(l + 35));
    border-radius: var(--radius);

    cursor: pointer;

    backdrop-filter: blur(4px);

    transition:
      background-color 0.25s,
      border-color 0.25s,
      color 0.25s;
  }

  button:active {
    background-color: hsl(from var(--button-background) h calc(s - 10) l);
    border-color: rgba(255, 255, 255, 0.2);
    color: hsl(from var(--button-background) h calc(s - 25) calc(l + 55));
  }

  span {
    position: absolute;
    width: 10px;
    height: 10px;

    inset: 50%;
    transform: translate(-50%, -50%);

    background-color: aqua;
    opacity: 0;
  }
</style>
