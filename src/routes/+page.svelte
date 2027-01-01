<script lang="ts">
  import Acordian from '../components/Acordian.svelte';
  import ButtonBorder from '../components/ButtonBorder/ButtonBorder.svelte';
  import Carousel from '../components/Carousel/Carousel.svelte';
  import ChipFade from '../components/ChipFade/ChipFade.svelte';
  import Collision from '../components/Collision.svelte';
  import Cursor from '../components/Cursor/Cursor.svelte';
  import InvertColor from '../components/invertColor/invertColor.svelte';
  import Nav from '../components/Nav/Nav.svelte';
  import Popover from '../components/Popover.svelte';
  import RainbowLine from '../components/RainbowLine.svelte';
  import Random from '../components/Random.svelte';
  import RangeInput from '../components/Range/RangeInput.svelte';
  import RingButton from '../components/RingButton/RingButton.svelte';
  // import Texture from '../components/Texture/Texture.svelte';
  import TiltableCard from '../components/TiltableCard/TiltableCard.svelte';

  let altPressed = $state(false);

  function handleKeydown(event: KeyboardEvent) {
    if (event.key === 'Alt') {
      event.preventDefault();
      altPressed = true;
    }
  }

  function handleKeyup(event: KeyboardEvent) {
    if (event.key === 'Alt') {
      event.preventDefault();
      altPressed = false;
    }
  }

  function handleBlur() {
    altPressed = false;
  }

  function jump(direction: 'top' | 'bottom') {
    window.scrollTo({
      top: direction === 'top' ? 0 : document.documentElement.scrollHeight,
      behavior: 'smooth'
    });
  }
</script>

<svelte:window onkeydown={handleKeydown} onkeyup={handleKeyup} onblur={handleBlur} />

<div class="wrapper" class:alt-pressed={altPressed}>
  <Carousel />

  <Nav />

  <Acordian />

  <!-- <Texture /> -->

  <Popover />

  <section class="rainbow">
    <div class="demo">
      <RainbowLine />
    </div>

    <div class="about">
      <h2 class="title">Rainbow Line</h2>
      <p class="description">The rainbowline that i use a lot</p>
    </div>
  </section>

  <TiltableCard />

  <Cursor />

  <ChipFade />

  <RangeInput />

  <RingButton />

  <ButtonBorder />

  <Random />

  <InvertColor />

  <Collision />
</div>

<div class="jump-group">
  <button aria-label="scroll to top" onclick={() => jump('top')}>↑</button>
  <button aria-label="scroll to bottom" onclick={() => jump('bottom')}>↓</button>
</div>

<style>
  :global(body) {
    --cursor: url('$lib/assets/myArrow.svg'), auto;
    display: flex;
    flex-direction: column;
    align-items: center;
    height: auto;
    cursor: var(--cursor);
  }

  .wrapper {
    padding-block: var(--spacing-32) 100px;
    max-width: 1000px;
    width: 100%;
  }

  .rainbow {
    max-height: 800px;
    width: 100%;
    background-color: var(--section-bg);
    padding: var(--spacing-16);
    margin-bottom: var(--spacing-32);

    div {
      margin-top: var(--spacing-32);
    }
  }

  .demo {
    width: 100%;
    display: flex;
    justify-content: center;
    align-items: center;
    position: relative;
  }

  .jump-group {
    position: fixed;
    right: 0;
    bottom: 0;
    z-index: 1;

    display: flex;
    flex-direction: column;
    gap: var(--spacing-8);

    background-color: var(--section-bg);
    padding: var(--spacing-10);
    margin: var(--spacing-16);
  }

  .jump-group button {
    padding: var(--spacing-10) var(--spacing-16);

    border: none;
    border-radius: var(--radius);
    background-color: light-dark(
      hsl(from var(--background) h s calc(l - 10)),
      hsl(from var(--background) h s calc(l + 10))
    );

    cursor: pointer;
    font-size: var(--font-20);

    transition: background-color 0.2s;
  }
  .jump-group button:hover {
    background-color: light-dark(
      hsl(from var(--background) h s calc(l - 15)),
      hsl(from var(--background) h s calc(l + 15))
    );
  }
</style>
