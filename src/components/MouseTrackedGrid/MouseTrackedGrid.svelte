<script lang="ts">
  type cursorPostion = {
    x: number;
    y: number;
  };
  let cursorPosition: cursorPostion = $state({ x: 100, y: 100 });

  function trackCursor(event: PointerEvent) {
    const target = event.currentTarget;
    if (!(target instanceof HTMLElement)) return;

    const bounds = target.getBoundingClientRect();

    cursorPosition = {
      x: event.clientX - bounds.left,
      y: event.clientY - bounds.top
    };
  }
</script>

<section>
  <div class="demo" role="presentation" onpointermove={trackCursor}>
    <div class="cursor" style:left="{cursorPosition.x}px" style:top="{cursorPosition.y}px"></div>
    <div class="cover"></div>
    <div class="text">.space</div>
  </div>

  <div class="about">
    <h2 class="title">Mouse tracked grid</h2>
    <p class="description">Youtume mouse track glow but also have a grid in front of it</p>
  </div>
</section>

<style>
  section {
    --demo-border: light-dark(rgb(207, 207, 207), rgb(21, 21, 21));
    --font-size: 10rem;
    max-height: 800px;
    width: 100%;
    background-color: var(--section-bg);
    padding: var(--spacing-16);
    margin-bottom: var(--spacing-32);
  }

  .demo {
    position: relative;
    width: 100%;
    height: 500px;
    border: 4px solid var(--demo-border);
    overflow: hidden;
  }

  .demo::before {
    content: '';
    position: absolute;
    inset: 0;
    z-index: 1;

    backdrop-filter: blur(40px);
  }
  .demo:after {
    content: '';
    position: absolute;
    inset: 0;
    z-index: 1;

    background: url('./noise.svg');
    opacity: 0.1;
  }

  .cursor {
    --opacity: 1;

    position: absolute;

    width: 300px;
    height: 300px;
    border-radius: 100vw;
    transform: translate(-50%, -50%);

    background: radial-gradient(
      circle,
      hsl(from var(--accent) h s l / var(--opacity)),
      transparent 70%
    );
  }

  .cover {
    position: absolute;
    inset: 0;

    background-color: var(--section-bg);
    clip-path: polygon(10% 15%, 15% 15%, 15% 25%, 10% 25%);

    z-index: 1;
  }

  .text {
    position: absolute;
    inset: 0;

    display: grid;
    place-items: center;

    color: var(--text);
    font-family: var(--font-roboto-mono);
    font-size: var(--font-size);

    z-index: 1;

    transition: color 0.33s;
  }
  .demo:hover .text {
    color: var(--section-bg);
  }
</style>
