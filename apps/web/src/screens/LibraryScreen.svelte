<script lang="ts">
  import en from '@eyesup/ui/strings/en.json';
  import Button from '@eyesup/ui/Button.svelte';
  import HubShell from './HubShell.svelte';
  import type { OwnTextRecord } from '../storage/types.js';

  let {
    t,
    trackLine = undefined,
    ownTitle = $bindable(''),
    ownBody = $bindable(''),
    ownTexts,
    coderEnabled = false,
    numbersEnabled = false,
    onOrient,
    onTimedTest,
    onCoder,
    onNumbers,
    onSaveOwnText,
    onPractiseDraft,
    onPractiseOwnText,
    onDeleteOwnText,
  }: {
    t: typeof en;
    trackLine?: string | undefined;
    ownTitle?: string;
    ownBody?: string;
    ownTexts: OwnTextRecord[];
    coderEnabled?: boolean;
    numbersEnabled?: boolean;
    onOrient: () => void;
    onTimedTest: () => void;
    onCoder: () => void;
    onNumbers: () => void;
    onSaveOwnText: () => void;
    onPractiseDraft: () => void;
    onPractiseOwnText: (text: OwnTextRecord) => void;
    onDeleteOwnText: (id: number) => void;
  } = $props();

  const charCount = $derived(ownBody.trim().length);
</script>

<HubShell {t} route="library" {trackLine}>
  <div class="head">
    <h1>{t.library.title}</h1>
    <span class="meta">{t.library.subtitle}</span>
  </div>

  <div class="tabs" role="tablist" aria-label={t.library.title}>
    <button type="button" class="tab on" role="tab" aria-selected="true">{t.library.ownText}</button>
    {#if coderEnabled}
      <button type="button" class="tab" role="tab" onclick={onCoder}>{t.library.coder}</button>
    {/if}
    {#if numbersEnabled}
      <button type="button" class="tab" role="tab" onclick={onNumbers}>{t.library.numbers}</button>
    {/if}
    <button type="button" class="tab" role="tab" onclick={onTimedTest}>{t.library.timedTest}</button>
    <button type="button" class="tab" role="tab" onclick={onOrient}>{t.library.orient}</button>
  </div>

  <div class="grid">
    <section class="card paste" aria-labelledby="own-text-heading">
      <h2 id="own-text-heading">{t.library.ownTextPaste}</h2>
      <label class="field">
        <span class="sr-only">{t.library.ownTextTitle}</span>
        <input type="text" bind:value={ownTitle} placeholder={t.library.ownTextTitle} />
      </label>
      <label class="field">
        <span class="sr-only">{t.library.ownTextBody}</span>
        <textarea rows="8" bind:value={ownBody} placeholder={t.library.ownTextBody}></textarea>
      </label>
      <div class="badges">
        <span class="pill">{t.library.ownTextChars.replace('{n}', String(charCount))}</span>
        <span class="privacy">{t.library.ownTextPrivacy}</span>
      </div>
      <div class="paste-actions">
        <button type="button" class="secondary" onclick={onSaveOwnText}>{t.library.ownTextSave}</button>
        {#if ownBody.trim()}
          <Button onclick={onPractiseDraft}>{t.library.ownTextPractise}</Button>
        {/if}
      </div>
    </section>

    <section class="saved" aria-labelledby="saved-heading">
      <h2 id="saved-heading">{t.library.ownTextSaved}</h2>
      {#if ownTexts.length === 0}
        <p class="empty">{t.library.ownTextEmpty}</p>
      {:else}
        <ul class="saved-list">
          {#each ownTexts as text}
            <li class="saved-card">
              <strong>{text.title}</strong>
              <div class="saved-actions">
                <Button variant="secondary" onclick={() => onPractiseOwnText(text)}
                  >{t.library.ownTextPractise}</Button
                >
                <button type="button" class="linkish" onclick={() => onDeleteOwnText(text.id)}
                  >{t.library.ownTextDelete}</button
                >
              </div>
            </li>
          {/each}
        </ul>
      {/if}
    </section>
  </div>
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
  .tabs {
    display: flex;
    flex-wrap: wrap;
    gap: 4px 16px;
    border-bottom: 1px solid var(--color-surface-border, #e4e1da);
  }
  .tab {
    font: inherit;
    font-size: 15px;
    font-weight: 700;
    color: var(--color-ink-secondary, #5b616b);
    background: transparent;
    border: none;
    border-bottom: 3px solid transparent;
    padding: 10px 4px 12px;
    cursor: pointer;
    min-height: var(--target-touch, 44px);
  }
  .tab.on {
    color: var(--color-accent, #2f5bea);
    border-bottom-color: var(--color-accent, #2f5bea);
  }
  .grid {
    display: grid;
    grid-template-columns: minmax(0, 1.4fr) minmax(240px, 0.8fr);
    gap: 20px;
    align-items: start;
  }
  @media (max-width: 900px) {
    .grid {
      grid-template-columns: 1fr;
    }
  }
  .card,
  .saved-card {
    padding: 20px;
    border-radius: 14px;
    background: var(--color-surface-card, #fff);
    border: 1px solid var(--color-surface-border, #e4e1da);
  }
  .paste {
    display: flex;
    flex-direction: column;
    gap: 14px;
  }
  .field {
    display: flex;
    flex-direction: column;
    gap: 6px;
  }
  input,
  textarea {
    font: inherit;
    font-family: var(--font-family-ui, 'Atkinson Hyperlegible', system-ui, sans-serif);
    font-size: 16px;
    color: var(--color-ink-primary, #16181d);
    background: var(--color-surface-muted, #f1efea);
    border: 1px solid var(--color-surface-border, #e4e1da);
    border-radius: 10px;
    padding: 12px 14px;
    width: 100%;
    box-sizing: border-box;
  }
  textarea {
    resize: vertical;
    min-height: 10rem;
    line-height: 1.5;
  }
  .badges {
    display: flex;
    flex-wrap: wrap;
    gap: 10px;
    align-items: center;
  }
  .pill {
    display: inline-flex;
    padding: 4px 10px;
    border-radius: 999px;
    background: var(--color-surface-muted, #f1efea);
    border: 1px solid var(--color-surface-border, #e4e1da);
    font-size: 13px;
    font-weight: 700;
  }
  .privacy {
    font-size: 13px;
    color: var(--color-ink-secondary, #5b616b);
  }
  .paste-actions {
    display: flex;
    flex-wrap: wrap;
    gap: 10px;
    justify-content: flex-end;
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
  .saved {
    display: flex;
    flex-direction: column;
    gap: 12px;
  }
  .saved-list {
    margin: 0;
    padding: 0;
    list-style: none;
    display: flex;
    flex-direction: column;
    gap: 10px;
  }
  .saved-card {
    display: flex;
    flex-direction: column;
    gap: 12px;
  }
  .saved-actions {
    display: flex;
    flex-wrap: wrap;
    gap: 8px;
    align-items: center;
  }
  .linkish {
    font: inherit;
    font-size: 14px;
    font-weight: 700;
    color: var(--color-state-error, #d12f45);
    background: transparent;
    border: none;
    cursor: pointer;
    min-height: var(--target-touch, 44px);
    padding: 8px 4px;
  }
  .empty {
    margin: 0;
    color: var(--color-ink-secondary, #5b616b);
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
