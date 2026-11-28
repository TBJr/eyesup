<script lang="ts">
  import type { Track } from '@eyesup/engine';
  import en from '@eyesup/ui/strings/en.json';
  import Logo from '@eyesup/ui/Logo.svelte';
  import Button from '@eyesup/ui/Button.svelte';

  let {
    t,
    placedTrack,
    activeTrack,
    placementReason,
    detectedLayout,
    trackOptions,
    sightedWpm = null as number | null,
    blindWpm = null as number | null,
    blindAccuracy = null as number | null,
    homeScore = null as number | null,
    onOverride,
    onLayoutChange,
    onContinue,
  }: {
    t: typeof en;
    placedTrack: string;
    activeTrack: Track;
    placementReason: string;
    detectedLayout: string;
    trackOptions: Track[];
    sightedWpm?: number | null;
    blindWpm?: number | null;
    blindAccuracy?: number | null;
    homeScore?: number | null;
    onOverride: (track: Track) => void;
    onLayoutChange: (layoutId: string) => void;
    onContinue: () => void;
  } = $props();

  let showOverride = $state(false);
  let showLayoutPick = $state(false);

  const trackLabels = $derived({
    foundations: t.result.trackFoundations,
    retrain: t.result.trackRetrain,
    adaptive: t.result.trackAdaptive,
    fluency: t.result.trackFluency,
  } as Record<Track, string>);

  const layoutLabels = $derived({
    'qwerty-us': t.result.layoutQwertyUs,
    'qwerty-uk': t.result.layoutQwertyUk,
    'azerty-fr': t.result.layoutAzertyFr,
  } as Record<string, string>);

  const placedLabel = $derived(trackLabels[placedTrack as Track] ?? placedTrack);
  const layoutLabel = $derived(layoutLabels[detectedLayout] ?? detectedLayout);
  const headlineParts = $derived(t.result.headline.split('{track}'));

  const ctaLabel = $derived(
    activeTrack === 'foundations' || activeTrack === 'retrain'
      ? t.result.startOrient
      : t.result.startPractice,
  );

  const hasMetrics = $derived(
    sightedWpm != null || blindWpm != null || homeScore != null,
  );
</script>

<div class="result" data-testid="result-screen">
  <header class="top">
    <Logo label={t.app.name} />
    <span class="top-label">{t.result.title}</span>
  </header>
  <div class="main">
    <div class="inner">
      <div class="hero">
        <span class="eyebrow">{t.result.eyebrow}</span>
        <h1>
          {headlineParts[0]}<span class="track-accent">{placedLabel}</span>{headlineParts[1] ?? ''}
        </h1>
        <p class="reason">
          <strong>{t.result.reason}:</strong>
          {placementReason}
        </p>
      </div>

      {#if hasMetrics}
        <div class="metrics" role="list">
          {#if sightedWpm != null}
            <div class="metric" role="listitem">
              <span class="metric-label">{t.result.metricSighted}</span>
              <span class="metric-value"
                >{Math.round(sightedWpm)}
                <span class="metric-unit">{t.result.metricWpm}</span></span
              >
              <span class="metric-hint">{t.result.metricCheck1}</span>
            </div>
          {/if}
          {#if blindWpm != null}
            <div class="metric" role="listitem">
              <span class="metric-label">{t.result.metricBlind}</span>
              <span class="metric-value"
                >{Math.round(blindWpm)}
                <span class="metric-unit"
                  >{t.result.metricWpm}{blindAccuracy != null
                    ? ` · ${Math.round(blindAccuracy * 100)}%`
                    : ''}</span
                ></span
              >
              <span class="metric-hint">{t.result.metricCheck2}</span>
            </div>
          {/if}
          {#if homeScore != null}
            <div class="metric" role="listitem">
              <span class="metric-label">{t.result.metricHome}</span>
              <span class="metric-value"
                >{homeScore} <span class="metric-unit">{t.result.metricOfHome}</span></span
              >
              <span class="metric-hint">{t.result.metricCheck2}</span>
            </div>
          {/if}
        </div>
      {/if}

      <div class="next card">
        <h2>{t.result.nextTitle}</h2>
        <ol>
          <li>
            <span class="step" aria-hidden="true">1</span>
            <span>{t.result.next1}</span>
          </li>
          <li>
            <span class="step" aria-hidden="true">2</span>
            <span>{t.result.next2}</span>
          </li>
          <li>
            <span class="step" aria-hidden="true">3</span>
            <span>{t.result.next3}</span>
          </li>
        </ol>
      </div>

      <div class="layout-bar card">
        <span
          >{t.result.layout}: <b>{layoutLabel}</b></span
        >
        {#if showLayoutPick}
          <label class="field">
            <span class="sr-only">{t.result.changeLayout}</span>
            <select
              value={detectedLayout}
              onchange={(e) => {
                onLayoutChange(e.currentTarget.value);
                showLayoutPick = false;
              }}
            >
              <option value="qwerty-us">{t.result.layoutQwertyUs}</option>
              <option value="qwerty-uk">{t.result.layoutQwertyUk}</option>
              <option value="azerty-fr">{t.result.layoutAzertyFr}</option>
            </select>
          </label>
        {:else}
          <button type="button" class="linkish" onclick={() => (showLayoutPick = true)}>
            {t.result.changeLayout}
          </button>
        {/if}
      </div>

      {#if showOverride}
        <div class="card override">
          <p data-testid="placed-track" hidden>{placedTrack}</p>
          <p data-testid="active-track" hidden>{activeTrack}</p>
          <label class="field">
            {t.result.override}
            <select
              value={activeTrack}
              onchange={(e) => onOverride(e.currentTarget.value as Track)}
            >
              {#each trackOptions as tr}
                <option value={tr}>{trackLabels[tr] ?? tr}</option>
              {/each}
            </select>
          </label>
        </div>
      {:else}
        <p data-testid="placed-track" hidden>{placedTrack}</p>
        <p data-testid="active-track" hidden>{activeTrack}</p>
      {/if}

      <div class="actions">
        <button
          type="button"
          class="linkish elsewhere"
          onclick={() => (showOverride = !showOverride)}
        >
          {t.result.startElsewhere}
        </button>
        <Button
          kbd="Enter"
          onclick={() => {
            showLayoutPick = false;
            onContinue();
          }}>{ctaLabel}</Button
        >
      </div>
      <p class="hint">{t.result.continue}</p>
    </div>
  </div>
</div>

<style>
  .result {
    min-height: 100vh;
    display: flex;
    flex-direction: column;
    background: var(--color-surface-page, #f6f4ef);
    color: var(--color-ink-primary, #16181d);
    font-family: var(--font-family-ui, 'Atkinson Hyperlegible', system-ui, sans-serif);
  }
  .top {
    display: flex;
    align-items: center;
    justify-content: space-between;
    gap: 16px;
    flex-wrap: wrap;
    padding: 18px 32px;
    border-bottom: 1px solid var(--color-surface-border, #e4e1da);
    background: var(--color-surface-card, #fff);
  }
  .top-label {
    font-size: 14px;
    color: var(--color-ink-secondary, #5b616b);
  }
  .main {
    flex: 1;
    display: flex;
    justify-content: center;
    padding: 40px 24px;
  }
  .inner {
    width: 100%;
    max-width: 1040px;
    display: flex;
    flex-direction: column;
    gap: 24px;
  }
  .hero {
    display: flex;
    flex-direction: column;
    gap: 10px;
  }
  .eyebrow {
    font-size: 13px;
    font-weight: 700;
    color: var(--color-ink-secondary, #5b616b);
    letter-spacing: 0.08em;
    text-transform: uppercase;
  }
  h1 {
    margin: 0;
    font-size: clamp(28px, 4vw, 40px);
    line-height: 1.1;
    font-weight: 700;
    letter-spacing: -0.02em;
  }
  .track-accent {
    color: var(--color-accent, #2f5bea);
  }
  .reason {
    margin: 0;
    font-size: 17px;
    line-height: 1.55;
    color: var(--color-ink-secondary, #5b616b);
    max-width: 760px;
  }
  .metrics {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
    gap: 16px;
  }
  .metric,
  .card {
    padding: 18px 20px;
    border-radius: 14px;
    background: var(--color-surface-card, #fff);
    border: 1px solid var(--color-surface-border, #e4e1da);
  }
  .metric {
    display: flex;
    flex-direction: column;
    gap: 4px;
  }
  .metric-label,
  .metric-hint {
    font-size: 14px;
    color: var(--color-ink-secondary, #5b616b);
  }
  .metric-hint {
    font-size: 13px;
  }
  .metric-value {
    font-size: 32px;
    font-weight: 700;
    line-height: 1.2;
  }
  .metric-unit {
    font-size: 16px;
    font-weight: 400;
    color: var(--color-ink-secondary, #5b616b);
  }
  .next h2 {
    margin: 0 0 14px;
    font-size: 18px;
    font-weight: 700;
  }
  .next ol {
    margin: 0;
    padding: 0;
    list-style: none;
    display: flex;
    flex-direction: column;
    gap: 14px;
  }
  .next li {
    display: flex;
    gap: 12px;
    font-size: 15px;
    line-height: 1.45;
  }
  .step {
    width: 26px;
    height: 26px;
    border-radius: 13px;
    background: var(--color-ink-primary, #16181d);
    color: var(--color-surface-page, #f6f4ef);
    display: flex;
    align-items: center;
    justify-content: center;
    font-weight: 700;
    font-size: 13px;
    flex: none;
  }
  .layout-bar {
    display: flex;
    align-items: center;
    justify-content: space-between;
    gap: 16px;
    flex-wrap: wrap;
    padding: 14px 18px;
    font-size: 15px;
  }
  .field {
    display: flex;
    flex-direction: column;
    gap: 6px;
    font-size: 15px;
    color: var(--color-ink-secondary, #5b616b);
  }
  select {
    appearance: none;
    font: inherit;
    font-family: var(--font-family-ui, 'Atkinson Hyperlegible', system-ui, sans-serif);
    font-size: 16px;
    color: var(--color-ink-primary, #16181d);
    background-color: var(--color-surface-muted, #f1efea);
    background-image: linear-gradient(45deg, transparent 50%, var(--color-ink-secondary, #5b616b) 50%),
      linear-gradient(135deg, var(--color-ink-secondary, #5b616b) 50%, transparent 50%);
    background-position:
      calc(100% - 18px) calc(50% - 3px),
      calc(100% - 12px) calc(50% - 3px);
    background-size: 6px 6px;
    background-repeat: no-repeat;
    border: 1px solid var(--color-surface-border, #e4e1da);
    border-radius: 10px;
    padding: 10px 36px 10px 12px;
    min-height: var(--target-touch, 44px);
    max-width: 20rem;
    cursor: pointer;
  }
  select:focus-visible {
    outline: 2px solid var(--color-accent, #2f5bea);
    outline-offset: 2px;
  }
  .linkish {
    font: inherit;
    font-size: 15px;
    font-weight: 700;
    color: var(--color-accent, #2f5bea);
    background: transparent;
    border: none;
    padding: 8px 4px;
    cursor: pointer;
    min-height: var(--target-touch, 44px);
  }
  .linkish:focus-visible {
    outline: 2px solid var(--color-accent, #2f5bea);
    outline-offset: 2px;
  }
  .actions {
    display: flex;
    align-items: center;
    justify-content: flex-end;
    gap: 14px;
    flex-wrap: wrap;
  }
  .hint {
    margin: 0;
    color: var(--color-ink-secondary, #5b616b);
    text-align: right;
    font-size: 15px;
  }
  .sr-only {
    position: absolute;
    width: 1px;
    height: 1px;
    padding: 0;
    margin: -1px;
    overflow: hidden;
    clip: rect(0, 0, 0, 0);
    white-space: nowrap;
    border: 0;
  }
</style>
