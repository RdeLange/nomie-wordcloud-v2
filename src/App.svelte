<script lang="ts">
  import { startSnapshots } from './snapshot';
  import { onMount } from 'svelte';
  import {
    cloudProblem, countWords, defaultClouds, fittedLargest, wordPx, keywordsFrom, newCloud, normaliseClouds, peopleIn, personNote, termsOf, weightOf,
    COLOURS, DAY_CHOICES, KICK_STARTER, KIND_NAMES, PEOPLE_DAYS, type Cloud, type Word,
  } from './clouds';
  import { paletteFrom, glassFrom, tintTextFrom, dangerTextFrom, type Palette, type Glass } from './palette';
  import { t, setLanguage } from './i18n/index.svelte';
  import { onPrefsChange } from './prefs-live';

  // the presets as a new user can start from them
  const PRESET_LIST = defaultClouds();

  let plugin: any;
  let view = $state<'modal' | 'widget'>('modal');
  let palette = $state<Palette>(paletteFrom(undefined));
  let glass = $state<Glass>(glassFrom(undefined));
  let tintText = $state(tintTextFrom(undefined));
  let dangerText = $state(dangerTextFrom(undefined));
  let scale = $state(1);

  // the modal: the list of clouds, the choice of a starting point, or the editor of one cloud
  let clouds = $state<Cloud[]>([]);
  let loaded = $state(false);
  let screen = $state<'list' | 'choose' | 'edit'>('list');
  let draft = $state<Cloud | null>(null);
  let keywordsText = $state('');

  // the widget: the cloud its index points at, and the words counted for it
  const widgetIndex = new URLSearchParams(window.location.search).get('widgetindex');
  let widgetCloud = $state<Cloud | null>(null);
  let words = $state<Word[]>([]);
  let status = $state<'loading' | 'ready' | 'missing'>('loading');

  const largest = $derived(words[0]?.count ?? 0);
  // The size of the widget: the frame the plugin is drawn in, read again when the widget is resized.
  // The most counted word takes the largest size at which all the words fit the frame, with the app's text size on top.
  let frame = $state({ width: window.innerWidth, height: window.innerHeight });
  // Read the frame again: when the widget opens, and whenever the frame is resized
  const readFrame = () => {
    frame = { width: window.innerWidth, height: window.innerHeight };
  };
  const largestPx = $derived(fittedLargest(words, frame.width, frame.height, scale));
  // The estimate uses average letter widths, and the real text can be wider. So the rendered cloud is measured, and the
  // size is reduced while its words overflow. The measured size is kept for the frame and the words it was measured for.
  let cloudEl = $state<HTMLElement | null>(null);
  let wordsRev = $state(0);
  let fit = $state<{ key: string; px: number; tries: number; shown: number } | null>(null);
  const fitKey = $derived(`${frame.width}x${frame.height}|${scale}|${wordsRev}|${words.length}|${largest}`);
  const fitted = $derived(fit && fit.key === fitKey ? fit : null);
  const sizePx = $derived(fitted ? fitted.px : largestPx);
  const fitTries = $derived(fitted ? fitted.tries : 0);
  // the words shown: all of them, unless even the smallest size leaves rows cut off at the bottom
  const shownCount = $derived(fitted ? fitted.shown : words.length);
  $effect(() => {
    const el = cloudEl;
    const key = fitKey;
    const px = sizePx;
    const tries = fitTries;
    const count = shownCount;
    if (!el || words.length === 0) return;
    const frameId = requestAnimationFrame(() => {
      // a row cut at the bottom edge counts as overflow, however small
      if (el.scrollHeight <= el.clientHeight + 1) return;
      if (px > 12 * scale && tries < 12) {
        const ratio = el.clientHeight / el.scrollHeight;
        fit = { key, px: Math.max(12 * scale, px * Math.min(0.97, ratio)), tries: tries + 1, shown: count };
        return;
      }
      // at the smallest size, the least counted words are left out, so no row is cut
      const bottom = el.getBoundingClientRect().bottom;
      const first = [...el.children].findIndex((li) => li.getBoundingClientRect().bottom > bottom + 1);
      if (first > 0 && first < count) fit = { key, px, tries, shown: first };
    });
    return () => cancelAnimationFrame(frameId);
  });
  const draftIsSaved = $derived(!!draft && clouds.some((c) => c.id === draft!.id));
  const draftProblem = $derived(draft ? cloudProblem({ ...draft, keywords: draft.kind === 'custom' ? keywordsFrom(keywordsText) : [] }) : null);

  const applyNomieValues = () => {
    if (!plugin?.prefs) return;
    palette = paletteFrom(plugin.prefs);
    setLanguage(plugin.prefs?.language);
    glass = glassFrom(plugin.prefs);
    tintText = tintTextFrom(plugin.prefs);
    dangerText = dangerTextFrom(plugin.prefs);
    scale = plugin.prefs.fontScale || 1;
  };

  // The clouds are kept under 'clouds'. The Nomie widget settings read the list of widgets under 'widgets' (id, name and emoji),
  // so that list is written with them. Storage keys all live in one file for the plugin, prefs.json.
  const save = async () => {
    await plugin?.storage.setItem('clouds', $state.snapshot(clouds));
    await plugin?.storage.setItem(
      'widgets',
      clouds.map((c) => ({ widgetid: c.id, name: c.name, emoji: c.emoji })),
    );
  };

  const ensureLoaded = async () => {
    if (loaded) return;
    await plugin.storage.init();
    clouds = normaliseClouds(plugin.storage.getItem('clouds'));
    await save();
    loaded = true;
  };

  // The words of a cloud over its days, the most counted first. A persons cloud counts the people in the notes.
  const countFor = async (cloud: Cloud, days: number = cloud.days): Promise<Word[]> => {
    const people = cloud.kind === 'persons' ? peopleIn((await plugin.searchNotes('', new Date(), PEOPLE_DAYS)) ?? []) : [];
    return countWords(termsOf(cloud, people), async (term) => ((await plugin.searchNotes(term, new Date(), days)) ?? []).length);
  };

  // The dashboard widget shows the cloud its index names. Without an index it shows the first cloud.
  const loadWidget = async () => {
    await ensureLoaded();
    widgetCloud = widgetIndex ? clouds.find((c) => c.id === widgetIndex) ?? null : clouds[0] ?? null;
    if (!widgetCloud) {
      status = 'missing';
      return;
    }
    status = 'loading';
    // the period is chosen in the dashboard's widget footer, and the app passes it in the frame's address (days)
    const days = Number(new URLSearchParams(location.search).get('days')) || widgetCloud.days;
    words = await countFor(widgetCloud, days);
    wordsRev += 1;
    status = 'ready';
  };

  const openCloud = (cloud: Cloud) => {
    draft = structuredClone($state.snapshot(cloud)) as Cloud;
    keywordsText = cloud.keywords.join(', ');
    screen = 'edit';
  };

  const startNew = (base: Omit<Cloud, 'id'>) => {
    draft = newCloud(base, clouds);
    keywordsText = draft.keywords.join(', ');
    screen = 'edit';
  };

  const presetBase = (preset: Cloud): Omit<Cloud, 'id'> => {
    const { id, ...base } = preset;
    return base;
  };

  const saveDraft = async () => {
    if (!draft || draftProblem) return;
    const next: Cloud = { ...$state.snapshot(draft), keywords: draft.kind === 'custom' ? keywordsFrom(keywordsText) : [] };
    clouds = draftIsSaved ? clouds.map((c) => (c.id === next.id ? next : c)) : [...clouds, next];
    await save();
    draft = null;
    screen = 'list';
  };

  const deleteDraft = async () => {
    if (!draft) return;
    const gone = draft;
    const res = await plugin.confirm(t('deleteQ'), t('deleteBody', { name: gone.name }));
    if (!res?.value) return;
    clouds = clouds.filter((c) => c.id !== gone.id);
    await save();
    draft = null;
    screen = 'list';
  };

  // Tapping a person in the persons cloud starts a note about them
  const tapWord = (word: Word) => {
    if (widgetCloud?.kind === 'persons') plugin.openNoteEditor(personNote(word.text));
  };

  onMount(() => {
    plugin = new NomiePlugin({
      name: 'Nomie Word Cloud',
      emoji: '☁️',
      description: 'A word cloud from the words in your notes: emotions, virtues, the people you write about, or your own words. Shown on the dashboard.',
      uses: ['searchNotes', 'openNoteEditor', 'getStorageItem', 'setStorageItem', 'confirm'],
      version: '2.0',
      addToCaptureMenu: true,
      addToMoreMenu: true,
      addToWidgets: true,
      // the widget's period is the one chosen in the dashboard footer (see the widget view)
      widgetTimeframe: true,
    });
    startSnapshots(plugin);
    onPrefsChange(plugin, () => applyNomieValues());
    plugin.onRegistered(async () => {
      applyNomieValues();
      await ensureLoaded();
    });
    window.addEventListener('resize', readFrame);
    // the body fills the frame, so a change of the frame size shows here too
    new ResizeObserver(readFrame).observe(document.body);
    plugin.onWidget(async () => {
      readFrame();
      // the frame can still be settling when the widget opens, so the size is read again after the layout
      requestAnimationFrame(readFrame);
      view = 'widget';
      applyNomieValues();
      await loadWidget();
    });
    plugin.onUIOpened(async () => {
      view = 'modal';
      applyNomieValues();
      await ensureLoaded();
      screen = 'list';
    });
  });
</script>

<div class="card" class:widget={view === 'widget'} style="--page: {palette.page}; --card: {palette.card}; --card-inner: {palette.cardInner}; --text: {palette.text}; --muted: {palette.textSecondary}; --line: {palette.separator}; --fill: {palette.fill}; --tint: {palette.tint}; --on-tint: {palette.onTint}; --tint-soft: {palette.tintSoft}; --danger: {dangerText}; --tint-text: {tintText}; --glass-fill: {glass.fill}; --glass-edge: {glass.edge}; --glass-blur: {glass.blur}; --glass-shadow: {glass.shadow}; --scale: {scale};">
  {#if view === 'widget'}
    <div class="head">
      <span>{widgetCloud?.emoji ?? '☁️'}</span>
      <span class="title">{widgetCloud?.name ?? t('wordCloud')}</span>
    </div>
    {#if status === 'missing'}
      <p class="muted">{t('goneWidget')}</p>
    {:else if status === 'loading'}
      <p class="muted">{t('counting')}</p>
    {:else if words.length === 0}
      <p class="muted">{t('noWords')}</p>
    {:else if widgetCloud}
      <ul class="cloud" bind:this={cloudEl}>
        {#each words.slice(0, shownCount) as word (word.text)}
          {@const weight = weightOf(word.count, largest)}
          <li>
            <button
              class="word"
              class:tap={widgetCloud.kind === 'persons'}
              style="font-size: {wordPx(weight, sizePx, 9 * scale)}px; font-weight: {weight > 0.6 ? 700 : 500}; color: color-mix(in srgb, {widgetCloud.color} {Math.round(45 + 55 * weight)}%, var(--text));"
              onclick={() => tapWord(word)}
            >{word.text}</button>
          </li>
        {/each}
      </ul>
    {/if}
  {:else}
    <header class="top">
      {#if screen !== 'list'}<button class="link" onclick={() => (screen = 'list')}>‹ {t('back')}</button>{/if}
      <h1>{screen === 'list' ? t('cloudsTitle') : draftIsSaved && screen === 'edit' ? draft?.name || t('wordCloud') : t('newCloud')}</h1>
    </header>
    {#if screen === 'list'}
      <p class="muted">{t('cloudsIntro')}</p>

      <section class="panel">
        {#each clouds as cloud (cloud.id)}
          <button class="row" onclick={() => openCloud(cloud)}>
            <span class="badge" style="background: {cloud.color}">{cloud.emoji}</span>
            <span class="text">
              <span class="title">{cloud.name}</span>
              <span class="muted">{cloud.description || KIND_NAMES[cloud.kind]}</span>
            </span>
            <span class="muted">{cloud.days} {t('daysShort')}</span>
          </button>
        {:else}
          <p class="muted pad">{t('noCloudsYet')}</p>
        {/each}
      </section>
      <button class="primary" onclick={() => (screen = 'choose')}>{t('newCloud')}</button>
    {:else if screen === 'choose'}
      <p class="muted">{t('chooseIntro')}</p>
      <div class="chips">
        {#each PRESET_LIST as preset (preset.id)}
          <button onclick={() => startNew(presetBase(preset))}>{preset.emoji} {preset.name}</button>
        {/each}
        <button onclick={() => startNew({ kind: 'custom', name: '', description: '', emoji: '☁️', color: COLOURS[0], days: 90, keywords: [] })}>✏️ {t('ownWords')}</button>
        <button onclick={() => startNew(KICK_STARTER)}>{KICK_STARTER.emoji} {KICK_STARTER.name}</button>
      </div>
    {:else if draft}

      <section class="panel">
        <label class="field">
          <span class="muted">{t('name')}</span>
          <input class="input" bind:value={draft.name} placeholder="My word cloud" />
        </label>
        <label class="field">
          <span class="muted">{t('description')}</span>
          <input class="input" bind:value={draft.description} placeholder="What the words are about" />
        </label>
        <label class="field">
          <span class="muted">{t('emoji')}</span>
          <input class="input emoji" bind:value={draft.emoji} maxlength="4" />
        </label>
      </section>

      {#if draft.kind === 'custom'}
        <h2>{t('words')}</h2>
        <section class="panel">
          <textarea class="input" rows="4" bind:value={keywordsText} placeholder="running, tennis, swimming"></textarea>
          <p class="muted hint">{t('wordsHint')}</p>
        </section>
      {:else}
        <p class="muted">{KIND_NAMES[draft.kind]} {t('listNote')}</p>
      {/if}

      <h2>{t('colour')}</h2>
      <section class="panel swatches">
        {#each COLOURS as c (c)}
          <button class="swatch" class:picked={draft.color === c} style="background: {c}" aria-label="Use this colour" onclick={() => (draft!.color = c)}></button>
        {/each}
      </section>

      <h2>{t('countedOver')}</h2>
      <div class="chips">
        {#each DAY_CHOICES as d (d)}
          <button class:active={draft.days === d} onclick={() => (draft!.days = d)}>{d} days</button>
        {/each}
      </div>

      {#if draftProblem}<p class="problem">{draftProblem}</p>{/if}
      <button class="primary" onclick={saveDraft} disabled={!!draftProblem}>{t('save')}</button>
      {#if draftIsSaved}<button class="danger" onclick={deleteDraft}>{t('deleteCloud')}</button>{/if}
    {/if}
  {/if}
</div>

<style>
  /* the header is a Liquid Glass bar (D-glass): the title and the back link stay at the top, and the content scrolls under them */
  .top { position: sticky; top: 0; z-index: 2; display: flex; align-items: center; gap: 12px; margin: -16px -16px 8px; padding: 16px 16px 10px; background: var(--glass-fill); -webkit-backdrop-filter: var(--glass-blur); backdrop-filter: var(--glass-blur); border-bottom: 1px solid var(--glass-edge); }
  .top h1 { margin: 0; }
  /* the app's text: its iOS font stack, and the rounded face for numbers (PLG-LF-07, PLG-LF-08) */
  :global(body) { margin: 0; font-family: -apple-system, BlinkMacSystemFont, 'SF Pro Text', system-ui, sans-serif; -webkit-font-smoothing: antialiased; --ios-font-rounded: ui-rounded, -apple-system, system-ui, sans-serif; }
  .card { box-sizing: border-box; min-height: 100vh; padding: 16px; background: var(--page); color: var(--text); font-size: calc(16px * var(--scale)); line-height: 1.4; }
  /* the words are sized against the smaller side of the widget, so a large widget shows large words */
  /* the widget card is the card colour of the app, not the page colour */
  .card.widget { container-type: size; min-height: 0; height: 100vh; padding: 12px; background: var(--card); font-size: calc(16px * var(--scale)); display: flex; flex-direction: column; }
  h1 { margin: 0; font-size: calc(26px * var(--scale)); font-weight: 700; }
  h2 { margin: 20px 0 6px; font-size: calc(13px * var(--scale)); font-weight: 600; color: var(--muted); text-transform: uppercase; letter-spacing: 0.04em; }
  .muted { margin: 4px 0; color: var(--muted); }
  .hint { font-size: calc(13px * var(--scale)); }
  .pad { padding: 12px 0; }
  .panel { padding: 8px 16px; border-radius: 16px; background: var(--card); margin: 12px 0; }
  .row { display: flex; align-items: center; gap: 12px; width: 100%; padding: 12px 0; border: 0; border-top: 1px solid var(--line); background: transparent; color: inherit; font: inherit; text-align: left; cursor: pointer; }
  .row:first-child { border-top: 0; }
  .text { display: flex; flex: 1; flex-direction: column; min-width: 0; }
  .title { font-weight: 600; }
  .badge { display: inline-flex; align-items: center; justify-content: center; width: 36px; height: 36px; border-radius: 10px; flex-shrink: 0; }
  /* the widget's header is small and muted, as the classic word cloud widget's, so the words have the room */
  .head { display: flex; align-items: center; gap: 6px; margin-bottom: 2px; font-size: calc(13px * var(--scale)); font-weight: 600; color: var(--muted); }
  .meta { margin-left: auto; color: var(--muted); }
  .link { border: 0; background: transparent; color: var(--tint); font: inherit; padding: 0; cursor: pointer; }
  .field { display: flex; flex-direction: column; gap: 4px; padding: 8px 0; }
  .input { box-sizing: border-box; width: 100%; padding: 10px 12px; border: 0; border-radius: 12px; background: var(--card-inner, var(--fill)); color: var(--text); font: inherit; }
  .emoji { width: 90px; }
  .swatches { display: flex; flex-wrap: wrap; gap: 10px; padding: 12px 16px; }
  .swatch { width: 28px; height: 28px; border: 0; border-radius: 50%; cursor: pointer; }
  .swatch.picked { outline: 2px solid var(--text); outline-offset: 2px; }
  .chips { display: flex; flex-wrap: wrap; gap: 6px; margin-top: 8px; }
  .chips button { padding: 8px 12px; border: 0; border-radius: 10px; background: var(--fill); color: var(--text); font: inherit; cursor: pointer; }
  .chips button.active { background: var(--tint-soft); color: var(--tint); font-weight: 600; }
  .primary { display: block; width: 100%; margin-top: 16px; padding: 12px; border: 0; border-radius: 12px; background: var(--tint); color: var(--on-tint); font: inherit; font-weight: 600; cursor: pointer; }
  .primary:disabled { opacity: 0.4; }
  .danger { display: block; width: 100%; margin-top: 10px; padding: 12px; border: 0; border-radius: 12px; background: transparent; color: var(--danger); font: inherit; cursor: pointer; }
  .problem { margin: 12px 0 0; color: var(--danger); }
  /* the cloud: words sized by how often they were counted, in the colour of the cloud. The most counted come first, at the top. */
  .cloud { display: flex; flex: 1; flex-wrap: wrap; align-content: flex-start; justify-content: center; gap: 0 8px; margin: 8px 0 0; padding: 0; list-style: none; min-height: 0; overflow: hidden; }
  .word { padding: 2px 4px; border: 0; border-radius: 8px; background: transparent; font: inherit; line-height: 1.2; cursor: default; }
  .word.tap { cursor: pointer; }
  .word.tap:hover { background: var(--tint-soft); }
</style>
