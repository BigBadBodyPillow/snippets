<section>
  <div class="demo"></div>

  <div class="about">
    <h2 class="title">Svg Transform</h2>
    <p class="description">Description</p>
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
    width: 100%;
    height: 300px;
    position: relative;

    border: 10px solid black;
    overflow: hidden;

    background:
      repeating-linear-gradient(
        to right,
        transparent 0,
        transparent 39px,
        hsl(from var(--text) h s l / 0.33) 40px
      ),
      repeating-linear-gradient(
        to bottom,
        transparent 0,
        transparent 39px,
        hsl(from var(--text) h s l / 0.33) 40px
      );
  }

  .demo::before {
    content: '';
    position: absolute;
    inset: 0;
    background: radial-gradient(
      ellipse 50% 200%,
      var(--section-bg) 0 40%,
      rgba(255, 255, 255, 0) 100%
    );
  }
</style>
