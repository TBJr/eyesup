<script lang="ts">
  import type { Layout } from '@eyesup/engine';
  import type { Snippet } from 'svelte';
  import en from '@eyesup/ui/strings/en.json';
  import Button from '@eyesup/ui/Button.svelte';
  import Keyboard from '../components/Keyboard.svelte';
  import HubShell from './HubShell.svelte';

  let {
    t,
    layout,
    streakDays,
    goalWpm,
    track,
    levels = {} as Record<string, number>,
    reducedMotion = false,
    onStart,
    extras,
  }: {
    t: typeof en;
    layout: Layout;
    streakDays: number;
    goalWpm: number;
    track: string;
    levels?: Record<string, number>;
    reducedMotion?: boolean;
    onStart: () => void;
    extras?: Snippet;
  } = $props();
</script>

<HubShell {t} route="today" trackLine={t.today.trackLine.replace('{track}', track)}>
  <div class="head">
    <h1>{t.today.title}</h1>
    <span class="meta">{t.today.goal}: {goalWpm} {t.practice.wpm}</span>
  </div>
  <div class="grid">
    <section class="hero-card">
      <span class="eyebrow">{t.today.sessionLabel}</span>
      <p class="lead">{t.today.handsHint}</p>
      <div class="hero-actions">
        <Button kbd="Enter" onclick={onStart}>{t.today.startCta}</Button>
        <p class="hero-hint">{t.today.start}</p>
      </div>
    </section>
    <section class="side-cards">
      <div class="panel">
        <div class="row">
          <span class="panel-label">{t.today.streak}</span>
          <strong class="stat">{streakDays} {t.today.days}</strong>
        </div>
        <p class="hint">{t.today.streakHint}</p>
      </div>
      {#if extras}
        {@render extras()}
      {/if}
    </section>
  </div>
  <section class="guide panel">
    <div class="guide-vis">
      <Keyboard
        {layout}
        mode="levels"
        hands="none"
        unit={30}
        {levels}
        numbers={true}
        framed={false}
        label={t.today.guideTitle}
        {reducedMotion}
      />
    </div>
    <div class="guide-copy">
      <h2>{t.today.guideTitle}</h2>
      <p class="hint">{t.today.guidePeek}</p>
    </div>
  </section>
</HubShell>

<style>
  .head {
    display: flex;
    align-items: baseline;
    justify-content: space-between;
    gap: 16px;
    flex-wrap: wrap;
  }
  h1 {
    margin: 0;
    font-size: clamp(28px, 4vw, 34px);
    font-weight: 700;
    letter-spacing: -0.02em;
  }
  h2 {
    margin: 0;
    font-size: 18px;
    font-weight: 700;
  }
  .meta {
    font-size: 15px;
    color: var(--color-ink-secondary, #5b616b);
  }
  .grid {
    display: grid;
    grid-template-columns: minmax(0, 1.6fr) minmax(240px, 0.9fr);
    gap: 16px;
  }
  @media (max-width: 900px) {
    .grid {
      grid-template-columns: 1fr;
    }
  }
  .hero-card {
    padding: 28px;
    border-radius: 18px;
    background: #16181d;
    color: #fff;
    display: flex;
    flex-direction: column;
    gap: 18px;
  }
  :global([data-theme='dark']) .hero-card,
  :global([data-theme='high-contrast']) .hero-card {
    background: var(--color-surface-card, #1b1e23);
    border: 1px solid var(--color-surface-border, #2a2e35);
    color: var(--color-ink-primary, #eceae4);
  }
  .eyebrow {
    font-size: 13px;
    font-weight: 700;
    letter-spacing: 0.08em;
    text-transform: uppercase;
    opacity: 0.75;
  }
  .lead {
    margin: 0;
    font-size: 22px;
    line-height: 1.35;
    font-weight: 700;
  }
  .hero-actions {
    display: flex;
    flex-wrap: wrap;
    align-items: center;
    gap: 16px;
  }
  .hero-hint {
    margin: 0;
    font-size: 14px;
    line-height: 1.4;
    opacity: 0.8;
    max-width: 22rem;
  }
  .side-cards {
    display: flex;
    flex-direction: column;
    gap: 16px;
  }
  .panel {
    padding: 18px 20px;
    border-radius: 14px;
    background: var(--color-surface-card, #fff);
    border: 1px solid var(--color-surface-border, #e4e1da);
    display: flex;
    flex-direction: column;
    gap: 10px;
  }
  .panel-label {
    font-size: 14px;
    color: var(--color-ink-secondary, #5b616b);
  }
  .stat {
    font-size: 28px;
    font-weight: 700;
    letter-spacing: -0.02em;
  }
  .row {
    display: flex;
    justify-content: space-between;
    align-items: baseline;
    gap: 12px;
  }
  .guide {
    display: flex;
    gap: 28px;
    align-items: center;
    flex-wrap: wrap;
  }
  .guide-vis {
    overflow-x: auto;
    max-width: 100%;
  }
  .guide-copy {
    flex: 1 1 240px;
    display: flex;
    flex-direction: column;
    gap: 10px;
  }
  .hint {
    margin: 0;
    font-size: 14px;
    line-height: 1.45;
    color: var(--color-ink-secondary, #5b616b);
  }
  :global(.side-cards .panel h2) {
    margin: 0;
    font-size: 16px;
  }
  :global(.side-cards .panel button) {
    font: inherit;
    font-family: var(--font-family-ui, 'Atkinson Hyperlegible', system-ui, sans-serif);
    font-size: 15px;
    font-weight: 700;
    min-height: var(--target-touch, 44px);
    padding: 10px 16px;
    border-radius: 10px;
    border: 1px solid var(--color-accent, #2f5bea);
    background: transparent;
    color: var(--color-accent, #2f5bea);
    cursor: pointer;
    align-self: flex-start;
  }
</style>
