<script lang="ts">
  import type { Track } from '@eyesup/engine';
  import en from '@eyesup/ui/strings/en.json';
  import HubShell from './HubShell.svelte';
  import type { ProfileRecord } from '../storage/types.js';

  let {
    t,
    trackLine = undefined,
    profile,
    trackOptions,
    goalOptions,
    placedTrackDiffers = false,
    onLayoutChange,
    onShapeChange,
    onTrackChange,
    onDailyChange,
    onGoalChange,
    onSwitchPlaced,
    onSoundChange,
    onTextSize,
    onTheme,
    onReducedMotion,
    onFingerMap,
    onDyslexia,
    onExport,
    onImport,
    onDelete,
    onReminderChange,
    onReminderOff,
  }: {
    t: typeof en;
    trackLine?: string | undefined;
    profile: ProfileRecord | null;
    trackOptions: Track[];
    goalOptions: number[];
    placedTrackDiffers?: boolean;
    onLayoutChange: (id: string) => void;
    onShapeChange: (shape: 'laptop' | 'full' | 'split') => void;
    onTrackChange: (track: Track) => void;
    onDailyChange: (mins: 5 | 12 | 20) => void;
    onGoalChange: (wpm: number) => void;
    onSwitchPlaced: () => void;
    onSoundChange: (on: boolean) => void;
    onTextSize: (delta: number) => void;
    onTheme: (theme: 'light' | 'dark' | 'high-contrast') => void;
    onReducedMotion: (on: boolean) => void;
    onFingerMap: (value: string) => void;
    onDyslexia: (on: boolean) => void;
    onExport: () => void;
    onImport: () => void;
    onDelete: () => void;
    onReminderChange: (raw: string | null) => void;
    onReminderOff: () => void;
  } = $props();

  const trackLabel = $derived({
    foundations: t.settings.trackFoundations,
    retrain: t.settings.trackRetrain,
    adaptive: t.settings.trackAdaptive,
    fluency: t.settings.trackFluency,
  } as Record<Track, string>);
</script>

<HubShell {t} route="settings" {trackLine}>
  <h1>{t.settings.title}</h1>

  <section class="card" aria-labelledby="settings-keyboard">
    <h2 id="settings-keyboard">{t.settings.groupKeyboard}</h2>
    <label class="field">
      <span class="label">{t.settings.layout}</span>
      <select
        value={profile?.layoutId}
        onchange={(e) => onLayoutChange(e.currentTarget.value)}
      >
        <option value="qwerty-us">{t.layouts.qwertyUs}</option>
        <option value="qwerty-uk">{t.layouts.qwertyUk}</option>
        <option value="azerty-fr">{t.layouts.azertyFr}</option>
      </select>
      <span class="hint">{t.settings.layoutHint}</span>
    </label>
    <label class="field">
      <span class="label">{t.settings.keyboardShape}</span>
      <select
        value={profile?.keyboardShape ?? 'laptop'}
        onchange={(e) =>
          onShapeChange(e.currentTarget.value as 'laptop' | 'full' | 'split')}
      >
        <option value="laptop">{t.settings.shapeLaptop}</option>
        <option value="full">{t.settings.shapeFull}</option>
        <option value="split">{t.settings.shapeSplit}</option>
      </select>
      <span class="hint">{t.settings.shapeHint}</span>
    </label>
  </section>

  <section class="card" aria-labelledby="settings-learning">
    <h2 id="settings-learning">{t.settings.groupLearning}</h2>
    <div class="field">
      <span class="label">{t.settings.track}</span>
      <div class="tiles" role="radiogroup" aria-label={t.settings.track}>
        {#each trackOptions as tr}
          <button
            type="button"
            class="tile"
            class:on={profile?.track === tr}
            role="radio"
            aria-checked={profile?.track === tr}
            onclick={() => onTrackChange(tr)}>{trackLabel[tr] ?? tr}</button
          >
        {/each}
      </div>
      <span class="hint">{t.settings.trackKeepProgress}</span>
      {#if placedTrackDiffers}
        <button type="button" class="secondary" onclick={onSwitchPlaced}
          >{t.settings.switchPlaced}</button
        >
      {/if}
    </div>
    <div class="field">
      <span class="label">{t.settings.dailySession}</span>
      <div class="tiles" role="radiogroup" aria-label={t.settings.dailySession}>
        {#each [5, 12, 20] as mins}
          <button
            type="button"
            class="tile"
            class:on={profile?.dailyMinutes === mins}
            role="radio"
            aria-checked={profile?.dailyMinutes === mins}
            onclick={() => onDailyChange(mins as 5 | 12 | 20)}
            >{mins === 5
              ? t.settings.daily5
              : mins === 12
                ? t.settings.daily12
                : t.settings.daily20}</button
          >
        {/each}
      </div>
    </div>
    <label class="field">
      <span class="label">{t.settings.goal}</span>
      <select
        value={profile?.goalWpm}
        onchange={(e) => onGoalChange(Number(e.currentTarget.value))}
      >
        {#each goalOptions as w}
          <option value={w}>{w}</option>
        {/each}
      </select>
    </label>
  </section>

  <section class="card" aria-labelledby="settings-access">
    <h2 id="settings-access">{t.settings.groupAccess}</h2>
    <div class="field">
      <span class="label">{t.settings.textSize}</span>
      <span class="hint"
        >{t.settings.textSizeValue.replace(
          '{n}',
          String(profile?.accessProfile.textSizePx ?? 28),
        )}</span
      >
      <div class="inline">
        <button type="button" class="secondary" onclick={() => onTextSize(-2)}
          >{t.controls.smaller}</button
        >
        <button type="button" class="secondary" onclick={() => onTextSize(2)}
          >{t.controls.larger}</button
        >
      </div>
    </div>
    <div class="checks">
      <label class="check">
        <input
          type="checkbox"
          checked={profile?.accessProfile.theme === 'dark'}
          onchange={(e) => onTheme(e.currentTarget.checked ? 'dark' : 'light')}
        />
        {t.settings.themeDark}
      </label>
      <label class="check">
        <input
          type="checkbox"
          checked={profile?.accessProfile.theme === 'high-contrast'}
          onchange={(e) =>
            onTheme(e.currentTarget.checked ? 'high-contrast' : 'light')}
        />
        {t.settings.themeHighContrast}
      </label>
      <label class="check">
        <input
          type="checkbox"
          checked={profile?.accessProfile.reducedMotion}
          onchange={(e) => onReducedMotion(e.currentTarget.checked)}
        />
        {t.settings.reducedMotion}
      </label>
      <label class="check">
        <input
          type="checkbox"
          checked={profile?.accessProfile.sound}
          onchange={(e) => onSoundChange(e.currentTarget.checked)}
        />
        {t.settings.sound}
      </label>
      <label class="check">
        <input
          type="checkbox"
          checked={profile?.accessProfile.font === 'dyslexia'}
          onchange={(e) => onDyslexia(e.currentTarget.checked)}
        />
        {t.settings.dyslexiaFont}
      </label>
    </div>
    <label class="field">
      <span class="label">{t.settings.fingerMap}</span>
      <select
        value={profile?.accessProfile.fingerMap ?? 'default'}
        onchange={(e) => onFingerMap(e.currentTarget.value)}
      >
        <option value="default">{t.settings.fingerMapDefault}</option>
        <option value="one-hand-left">{t.settings.fingerMapOneHandLeft}</option>
        <option value="one-hand-right">{t.settings.fingerMapOneHandRight}</option>
        <option value="reduced">{t.settings.fingerMapReduced}</option>
      </select>
    </label>
  </section>

  <section class="card" aria-labelledby="settings-data">
    <h2 id="settings-data">{t.settings.groupData}</h2>
    <p class="hint">{t.settings.dataSummary}</p>
    <div class="inline">
      <button type="button" class="secondary" onclick={onExport}>{t.settings.export}</button>
      <button type="button" class="secondary" onclick={onImport}>{t.settings.import}</button>
      <button type="button" class="danger" onclick={onDelete}>{t.settings.delete}</button>
    </div>
    <label class="field">
      <span class="label">{t.settings.reminderTime}</span>
      <input
        type="time"
        value={profile?.reminderTime ?? ''}
        onchange={(e) => onReminderChange(e.currentTarget.value || null)}
      />
      <span class="hint">{t.settings.reminderHint}</span>
    </label>
    {#if profile?.reminderTime}
      <button type="button" class="secondary" onclick={onReminderOff}
        >{t.settings.reminderOff}</button
      >
    {/if}
  </section>
</HubShell>

<style>
  h1 {
    margin: 0;
    font-size: clamp(28px, 4vw, 34px);
    font-weight: 700;
    letter-spacing: -0.02em;
  }
  h2 {
    margin: 0 0 4px;
    font-size: 18px;
    font-weight: 700;
  }
  .card {
    padding: 22px 24px;
    border-radius: 14px;
    background: var(--color-surface-card, #fff);
    border: 1px solid var(--color-surface-border, #e4e1da);
    display: flex;
    flex-direction: column;
    gap: 18px;
  }
  .field {
    display: flex;
    flex-direction: column;
    gap: 8px;
  }
  .label {
    font-size: 14px;
    font-weight: 700;
    color: var(--color-ink-primary, #16181d);
  }
  .hint {
    margin: 0;
    font-size: 13px;
    line-height: 1.45;
    color: var(--color-ink-secondary, #5b616b);
  }
  select,
  input[type='time'] {
    appearance: none;
    font: inherit;
    font-family: var(--font-family-ui, 'Atkinson Hyperlegible', system-ui, sans-serif);
    font-size: 16px;
    color: var(--color-ink-primary, #16181d);
    background-color: var(--color-surface-muted, #f1efea);
    border: 1px solid var(--color-surface-border, #e4e1da);
    border-radius: 10px;
    padding: 10px 14px;
    min-height: var(--target-touch, 44px);
    max-width: 24rem;
  }
  select {
    background-image: linear-gradient(45deg, transparent 50%, var(--color-ink-secondary, #5b616b) 50%),
      linear-gradient(135deg, var(--color-ink-secondary, #5b616b) 50%, transparent 50%);
    background-position:
      calc(100% - 18px) calc(50% - 3px),
      calc(100% - 12px) calc(50% - 3px);
    background-size: 6px 6px;
    background-repeat: no-repeat;
    padding-right: 36px;
  }
  .tiles {
    display: flex;
    flex-wrap: wrap;
    gap: 8px;
  }
  .tile {
    font: inherit;
    font-size: 15px;
    font-weight: 700;
    min-height: var(--target-touch, 44px);
    padding: 10px 16px;
    border-radius: 10px;
    border: 1px solid var(--color-surface-border, #e4e1da);
    background: var(--color-surface-muted, #f1efea);
    color: var(--color-ink-primary, #16181d);
    cursor: pointer;
  }
  .tile.on {
    border-color: var(--color-accent, #2f5bea);
    background: color-mix(in srgb, var(--color-accent, #2f5bea) 12%, transparent);
    box-shadow: inset 0 0 0 1px var(--color-accent, #2f5bea);
  }
  .checks {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
    gap: 10px 16px;
  }
  .check {
    display: flex;
    align-items: center;
    gap: 10px;
    font-size: 15px;
    min-height: var(--target-touch, 44px);
  }
  .check input {
    width: 18px;
    height: 18px;
    accent-color: var(--color-accent, #2f5bea);
  }
  .inline {
    display: flex;
    flex-wrap: wrap;
    gap: 10px;
  }
  .secondary {
    font: inherit;
    font-weight: 700;
    font-size: 15px;
    min-height: var(--target-touch, 44px);
    padding: 10px 16px;
    border-radius: 10px;
    border: 1px solid var(--color-surface-border, #e4e1da);
    background: var(--color-surface-card, #fff);
    color: var(--color-ink-primary, #16181d);
    cursor: pointer;
  }
  .danger {
    font: inherit;
    font-weight: 700;
    font-size: 15px;
    min-height: var(--target-touch, 44px);
    padding: 10px 16px;
    border-radius: 10px;
    border: 1px solid var(--color-state-error, #d12f45);
    background: transparent;
    color: var(--color-state-error, #d12f45);
    cursor: pointer;
  }
</style>
