<script lang="ts">
  import type { Layout } from '@eyesup/engine';
  import en from '@eyesup/ui/strings/en.json';
  import CrossoverChart from '@eyesup/ui/CrossoverChart.svelte';
  import Keyboard from '../components/Keyboard.svelte';
  import HubShell from './HubShell.svelte';
  import { fillTemplate } from '../lib/progress.js';
  import type { KeyStatRecord, MilestoneRecord, SessionRecord } from '../storage/types.js';

  let {
    t,
    layout,
    trackLine = undefined,
    eyesUpPoints,
    progressKeys,
    historySessions,
    progressMilestones,
    heatMap,
    crossover,
    baselineWpm,
    currentBlindWpm,
    reducedMotion = false,
  }: {
    t: typeof en;
    layout: Layout;
    trackLine?: string | undefined;
    eyesUpPoints: number;
    progressKeys: KeyStatRecord[];
    historySessions: SessionRecord[];
    progressMilestones: MilestoneRecord[];
    heatMap: Record<string, number>;
    crossover: {
      crossed: boolean;
      gap: number;
      projectedSessionsFromNow: number | null;
    } | null;
    /** Null when there is no baseline — hide the crossover chart (match Today). */
    baselineWpm: number | null;
    currentBlindWpm: number | null;
    reducedMotion?: boolean;
  } = $props();

  const sessionCount = $derived(historySessions.length);
</script>

<HubShell {t} route="progress" {trackLine}>
  <div class="head">
    <h1>{t.progress.title}</h1>
    <span class="meta"
      >{#if sessionCount > 0}
        {t.progress.metaLine
          .replace('{points}', `${t.progress.eyesUpPoints}: ${eyesUpPoints}`)
          .replace('{count}', String(sessionCount))
          .replace(
            '{sessions}',
            sessionCount === 1 ? t.progress.sessionOne : t.progress.sessionMany,
          )}
      {:else}
        {t.progress.eyesUpPoints}: {eyesUpPoints}
      {/if}</span
    >
  </div>

  <section class="card" aria-labelledby="heatmap-heading">
    <div class="card-head">
      <h2 id="heatmap-heading">{t.progress.heatmap}</h2>
      <p class="hint">{t.progress.heatmapHint}</p>
    </div>
    {#if progressKeys.length === 0}
      <p class="empty">{t.progress.noSessions}</p>
    {:else}
      <div class="heat-wrap">
        <Keyboard
          {layout}
          mode="heat"
          hands="none"
          heat={heatMap}
          numbers={true}
          framed={true}
          label={t.a11y.heatmap}
          {reducedMotion}
        />
      </div>
    {/if}
  </section>

  <div class="row">
    <section class="card grow" aria-labelledby="history-heading">
      <h2 id="history-heading">{t.progress.history}</h2>
      {#if historySessions.length === 0}
        <p class="empty">{t.progress.noSessions}</p>
      {:else}
        <ol class="history">
          {#each historySessions as s}
            <li>
              <span class="hist-wpm"
                >{(s.netWpm ?? 0).toFixed(0)}
                <span class="unit">{t.practice.wpm}</span></span
              >
              <span class="hist-acc">{((s.accuracy ?? 0) * 100).toFixed(0)}%</span>
            </li>
          {/each}
        </ol>
      {/if}
    </section>

    <section class="card" aria-labelledby="milestones-heading">
      <h2 id="milestones-heading">{t.progress.milestones}</h2>
      {#if progressMilestones.length === 0}
        <p class="empty">{t.progress.noMilestones}</p>
      {:else}
        <ul class="milestones">
          {#each progressMilestones as m}
            <li>
              <span class="check" aria-label={t.progress.milestoneDone}>{t.progress.milestoneMark}</span>
              <span
                >{t.progress.milestoneLine
                  .replace('{id}', m.id)
                  .replace('{date}', m.reachedAt.slice(0, 10))}</span
              >
            </li>
          {/each}
        </ul>
      {/if}
    </section>
  </div>

  {#if crossover && baselineWpm != null && currentBlindWpm != null}
    <section class="card" aria-labelledby="progress-crossover">
      <h2 id="progress-crossover">{t.progress.crossover}</h2>
      <CrossoverChart
        {baselineWpm}
        {currentBlindWpm}
        crossed={crossover.crossed}
        label={t.a11y.crossoverChart}
      />
      {#if crossover.crossed}
        <p class="hint">{t.today.crossoverReached}</p>
      {:else}
        <p class="hint">{t.today.crossover}: {crossover.gap.toFixed(1)}</p>
        {#if crossover.projectedSessionsFromNow != null}
          <p class="hint">
            {fillTemplate(t.today.crossoverProjected, crossover.projectedSessionsFromNow)}
          </p>
        {/if}
      {/if}
    </section>
  {/if}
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
  .card {
    padding: 20px;
    border-radius: 14px;
    background: var(--color-surface-card, #fff);
    border: 1px solid var(--color-surface-border, #e4e1da);
    display: flex;
    flex-direction: column;
    gap: 14px;
  }
  .card-head {
    display: flex;
    flex-direction: column;
    gap: 6px;
  }
  .row {
    display: grid;
    grid-template-columns: minmax(0, 1.4fr) minmax(220px, 0.8fr);
    gap: 16px;
  }
  @media (max-width: 900px) {
    .row {
      grid-template-columns: 1fr;
    }
  }
  .grow {
    min-width: 0;
  }
  .heat-wrap {
    overflow-x: auto;
  }
  .hint {
    margin: 0;
    font-size: 14px;
    line-height: 1.45;
    color: var(--color-ink-secondary, #5b616b);
  }
  .empty {
    margin: 0;
    color: var(--color-ink-secondary, #5b616b);
  }
  .history {
    margin: 0;
    padding: 0;
    list-style: none;
    display: flex;
    flex-direction: column;
    gap: 8px;
  }
  .history li {
    display: flex;
    justify-content: space-between;
    align-items: baseline;
    gap: 12px;
    padding: 10px 12px;
    border-radius: 10px;
    background: var(--color-surface-muted, #f1efea);
  }
  .hist-wpm {
    font-size: 20px;
    font-weight: 700;
  }
  .unit,
  .hist-acc {
    font-size: 14px;
    font-weight: 400;
    color: var(--color-ink-secondary, #5b616b);
  }
  .milestones {
    margin: 0;
    padding: 0;
    list-style: none;
    display: flex;
    flex-direction: column;
    gap: 10px;
  }
  .milestones li {
    display: flex;
    gap: 10px;
    align-items: flex-start;
    font-size: 14px;
    line-height: 1.4;
  }
  .check {
    width: 22px;
    height: 22px;
    border-radius: 11px;
    background: color-mix(in srgb, var(--color-state-correct, #1f8a4c) 18%, transparent);
    color: var(--color-state-correct, #1f8a4c);
    display: flex;
    align-items: center;
    justify-content: center;
    font-size: 12px;
    font-weight: 700;
    flex: none;
  }
</style>
