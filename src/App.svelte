<script>
  import { onMount } from 'svelte'
  import ByElectionCard from './lib/components/ByElectionCard.svelte'
  import ResultsModal from './lib/components/ResultsModal.svelte'
  import {
    EC_DISTRICTS_URL,
    EC_RESULTS_URL,
    HEADER_MARKER,
    PROXY_TEMPLATES,
    fetchText,
    normalizeRidingName,
    parseDistrictsIndex,
    parsePollsReporting,
    parseResults,
    ridingPageUrl
  } from './lib/ec.js'
  import { previousFor, previousCount } from './lib/previous.js'

  const REFRESH_OPTIONS = [30, 60, 120, 180, 240, 300]
  const MIN_REFRESH_MS = 30_000
  const MAX_REFRESH_MS = 300_000

  // Polls reporting comes from the per-riding ENR pages, which change far more
  // slowly than the vote counts, so re-fetch them at most once a minute rather
  // than on every results poll.
  const POLLS_REFRESH_MS = 60_000

  let REFRESH_MS = $state(MIN_REFRESH_MS)

  let ridings = $state([])
  let selected = $state(null)
  let status = $state('connecting')
  let error = $state('')
  let sourceLine = $state('')
  let fetchedAt = $state(null)
  let via = $state('')
  let proxyId = $state('jina')
  let sourceUrl = $state(EC_RESULTS_URL)
  let showSettings = $state(false)
  let nextRefresh = $state(0)
  let now = $state(Date.now())
  let openDistrict = $state(null)

  const proxy = $derived(PROXY_TEMPLATES.find((p) => p.id === proxyId) ?? PROXY_TEMPLATES[0])
  const previous = $derived(selected ? previousFor(selected.name) : null)
  const count = $state(previousCount)

  $effect(() => {
    if (!openDistrict || !ridings.length) return
    const match = ridings.find((r) => r.id === openDistrict)
    if (match) {
      selected = match
      openDistrict = null
    }
  })

  let timer = null
  let controller = null

  // Polls reporting, keyed by riding. Fetched from the per-riding ENR pages
  // through the same proxy fallback as the results download.
  let pollsById = $state({})
  let pollsController = null
  let pollsBusy = false
  let pollsLastAt = 0
  let districtIds = null

  /**
   * Tries the chosen proxy first, then falls back through the others so one
   * blocked proxy does not take the whole dashboard down. `check` throws when
   * the response is not the page we asked for.
   */
  async function fetchViaFallback(target, check, signal) {
    const ordered = [
      proxy,
      ...PROXY_TEMPLATES.filter((p) => p.id !== proxy.id && p.template)
    ]

    let lastError = null
    for (const option of ordered) {
      try {
        const text = await fetchText(target, option.template, signal)
        check(text)
        proxyId = option.id
        localStorage.setItem('byelection.proxy', option.id)
        return { text, label: option.label }
      } catch (err) {
        if (err.name === 'AbortError') throw err
        lastError = err
      }
    }
    throw lastError ?? new Error('No proxy could reach the source')
  }

  function checkResultsTable(text) {
    if (!text.includes(HEADER_MARKER)) {
      throw new Error('Proxy response did not contain the results table')
    }
  }

  function checkDistrictsIndex(text) {
    if (!/ElectoralDistricts\.aspx\?ed=\d+/.test(text)) {
      throw new Error('Districts page did not list any ridings')
    }
  }

  function checkPollsPage(text) {
    if (!parsePollsReporting(text)) {
      throw new Error('Riding page did not include a polls reporting line')
    }
  }

  async function load() {
    controller?.abort()
    controller = new AbortController()

    // Same-origin (relative) fixtures are read directly, no proxy fallback.
    if (sourceUrl.startsWith('/')) {
      try {
        const text = await fetchText(sourceUrl, '', controller.signal)
        checkResultsTable(text)
        apply(text, 'direct')
      } catch (err) {
        if (err.name === 'AbortError') return
        status = 'error'
        error = err?.message ?? 'unknown error'
        nextRefresh = Date.now() + REFRESH_MS
      }
      return
    }

    try {
      const { text, label } = await fetchViaFallback(
        sourceUrl,
        checkResultsTable,
        controller.signal
      )
      apply(text, label)
    } catch (err) {
      if (err.name === 'AbortError') return
      status = 'error'
      error = err?.message ?? 'unknown error'
      nextRefresh = Date.now() + REFRESH_MS
    }
  }

  async function loadPolls() {
    if (sourceUrl.startsWith('/') || !ridings.length) return
    if (pollsBusy || Date.now() - pollsLastAt < POLLS_REFRESH_MS) return

    pollsBusy = true
    pollsLastAt = Date.now()
    pollsController = new AbortController()

    try {
      // The ed ids the riding pages are addressed by are stable for the
      // event, so fetch the districts listing once and keep the map.
      if (!districtIds) {
        const { text } = await fetchViaFallback(
          EC_DISTRICTS_URL,
          checkDistrictsIndex,
          pollsController.signal
        )
        districtIds = parseDistrictsIndex(text)
      }

      for (const riding of ridings) {
        if (pollsController.signal.aborted) return
        const ed = districtIds.get(normalizeRidingName(riding.name))
        if (!ed) continue
        try {
          const { text } = await fetchViaFallback(
            ridingPageUrl(ed),
            checkPollsPage,
            pollsController.signal
          )
          pollsById[riding.id || riding.name] = parsePollsReporting(text)
        } catch (err) {
          if (err.name === 'AbortError') return
          // One riding's page failing should not stop the others.
        }
      }
    } catch (err) {
      if (err.name !== 'AbortError') {
        // Polls are a nice-to-have; the results keep flowing without them.
      }
    } finally {
      pollsBusy = false
    }
  }

  function apply(text, viaLabel) {
    const parsed = parseResults(text)

    // A truncated or half-written download parses to zero ridings. That must
    // not wipe the cards off the screen: keep the previous data up and try
    // again on the next poll rather than dropping back to the loading screen.
    if (!parsed.ridings.length && ridings.length) {
      status = 'error'
      error = 'source returned no ridings; keeping previous data'
      nextRefresh = Date.now() + REFRESH_MS
      return
    }

    ridings = parsed.ridings
    sourceLine = parsed.updatedLine
    fetchedAt = new Date()
    status = 'live'
    error = ''
    via = viaLabel
    nextRefresh = Date.now() + REFRESH_MS
    // Runs at most once a minute; the results poll drives it.
    loadPolls()
  }

  function startPolling() {
    stopPolling()
    load()
    timer = setInterval(load, REFRESH_MS)
    now = Date.now()
  }

  function stopPolling() {
    if (timer) clearInterval(timer)
    timer = null
  }

  // Clamp to the allowed window and snap to the nearest option so a stale or
  // hand-edited localStorage value can never put the poll outside 10s-60s.
  function normaliseRefreshMs(value) {
    const ms = Number(value)
    if (!Number.isFinite(ms)) return MIN_REFRESH_MS
    const clamped = Math.min(MAX_REFRESH_MS, Math.max(MIN_REFRESH_MS, ms))
    return (
      REFRESH_OPTIONS.reduce((best, seconds) =>
        Math.abs(seconds * 1000 - clamped) < Math.abs(best * 1000 - clamped) ? seconds : best
      ) * 1000
    )
  }

  function changeRefreshTime(time_ms) {
    REFRESH_MS = normaliseRefreshMs(time_ms)
    localStorage.setItem('byelection.refreshTime', String(REFRESH_MS))
    startPolling()
  }

  function changeProxy(id) {
    proxyId = id
    localStorage.setItem('byelection.proxy', id)
  }

  function changeSource(url) {
    sourceUrl = url
    localStorage.setItem('byelection.source', url)
  }

  onMount(() => {
    const savedProxy = localStorage.getItem('byelection.proxy')
    const savedSource = localStorage.getItem('byelection.source')
    const savedRefresh = localStorage.getItem('byelection.refreshTime')
    if (savedProxy && PROXY_TEMPLATES.some((p) => p.id === savedProxy)) proxyId = savedProxy
    if (savedSource) sourceUrl = savedSource
    if (savedRefresh) REFRESH_MS = normaliseRefreshMs(savedRefresh)

    const params = new URLSearchParams(window.location.search)
    if (params.get('source')) sourceUrl = params.get('source')
    if (params.get('proxy') && PROXY_TEMPLATES.some((p) => p.id === params.get('proxy'))) {
      proxyId = params.get('proxy')
    }
    openDistrict = params.get('open')

    startPolling()
    const tick = setInterval(() => (now = Date.now()), 1000)
    return () => {
      stopPolling()
      clearInterval(tick)
      controller?.abort()
      pollsController?.abort()
    }
  })

  const secondsLeft = $derived(Math.max(0, Math.ceil((nextRefresh - now) / 1000)))
  const countdownLabel = $derived(
    secondsLeft >= 60 ? `${Math.floor(secondsLeft / 60)}m ${secondsLeft % 60}s` : `${secondsLeft}s`
  )
</script>

<header class="topbar">
  <div class="brand">
    <h1>By-election live results</h1>
    <p>Elections Canada data</p>
  </div>

  <div class="status">
    <span class="dot" class:live={status === 'live'} class:error={status === 'error'}></span>
    <span class="line">
      {#if status === 'live'}
        live &mdash; next refresh in {countdownLabel}
      {:else if status === 'error'}
        error &mdash; {error}
      {:else}
        connecting
      {/if}
    </span>
    {#if sourceLine}
      <span class="line dim">{sourceLine}</span>
    {/if}
    <button class="gear" type="button" onclick={() => (showSettings = !showSettings)}>
      {showSettings ? 'close' : 'settings'}
    </button>
  </div>
</header>

{#if showSettings}
  <div class="settings">
    <label>
      <span>Source</span>
      <input
        type="text"
        value={sourceUrl}
        oninput={(event) => changeSource(event.currentTarget.value)}
      />
    </label>
    <label>
      <span>CORS proxy</span>
      <select value={proxyId} onchange={(event) => changeProxy(event.currentTarget.value)}>
        {#each PROXY_TEMPLATES as option (option.id)}
          <option value={option.id}>{option.label}</option>
        {/each}
      </select>
    </label>
    <label>
      <span>Refresh every</span>
      <select
        class="refresh-select"
        value={String(REFRESH_MS)}
        onchange={(event) => changeRefreshTime(event.currentTarget.value)}
      >
        {#each REFRESH_OPTIONS as seconds (seconds)}
          <option value={String(seconds * 1000)}>
            {seconds >= 60 ? `${seconds / 60}m` : `${seconds}s`}
          </option>
        {/each}
      </select>
    </label>
    <button type="button" onclick={load}>refresh now</button>
    <p class="hint">
      The Elections Canada download endpoint sends no CORS headers, so the browser reads it
      through r.jina.ai, the only reliable proxy &mdash; the others served stale or blocked
      responses and were removed.
    </p>
  </div>
{/if}

<main>
  {#if ridings.length}
    <div class="grid">
      {#each ridings as riding (riding.id)}
        <ByElectionCard
          {riding}
          polls={pollsById[riding.id || riding.name]}
          previous={previousFor(riding.name)}
          onopen={(r) => (selected = r)}
        />
      {/each}
    </div>
  {:else if status === 'error'}
    <p class="empty">Could not load results: {error}</p>
  {:else}
    <p class="empty">loading results...</p>
  {/if}
</main>

{#if selected}
  <ResultsModal
    riding={selected}
    polls={pollsById[selected.id || selected.name]}
    {previous}
    onclose={() => (selected = null)}
  />
{/if}

<style>
  .topbar {
    display: flex;
    align-items: flex-end;
    justify-content: space-between;
    gap: 1.5rem;
    flex-wrap: wrap;
    padding: 0.7rem 1.25rem;
    border-bottom: 1px solid var(--line);
    background: var(--panel);
  }

  h1 {
    margin: 0;
    font-size: 1.1rem;
    letter-spacing: 0.12em;
    text-transform: uppercase;
    color: var(--accent);
  }

  .brand p {
    margin: 0.2rem 0 0;
    font-size: 0.68rem;
    letter-spacing: 0.1em;
    text-transform: uppercase;
    color: var(--dim);
  }

  .status {
    display: flex;
    align-items: center;
    gap: 0.75rem;
    flex-wrap: wrap;
    font-size: 0.75rem;
  }

  .dot {
    width: 0.55rem;
    height: 0.55rem;
    background: var(--dim);
    display: inline-block;
  }

  .dot.live {
    background: var(--accent);
    box-shadow: 0 0 8px var(--accent);
  }

  .dot.error {
    background: var(--down);
  }

  .line.dim {
    color: var(--dim);
  }

  .gear {
    font: inherit;
    font-size: 0.7rem;
    letter-spacing: 0.1em;
    text-transform: uppercase;
    color: var(--dim);
    background: transparent;
    border: 1px solid var(--line);
    padding: 0.2rem 0.5rem;
    cursor: pointer;
  }

  .gear:hover {
    color: var(--accent);
    border-color: var(--accent);
  }

  .settings {
    display: flex;
    align-items: flex-end;
    gap: 1rem;
    flex-wrap: wrap;
    padding: 0.85rem 1.25rem;
    border-bottom: 1px solid var(--line);
    background: var(--panel-hi);
  }

  .settings label {
    display: flex;
    flex-direction: column;
    gap: 0.25rem;
  }

  .settings span {
    font-size: 0.72rem;
    letter-spacing: 0.12em;
    text-transform: uppercase;
    color: var(--dim);
  }

  input,
  select {
    font: inherit;
    font-size: 0.9rem;
    color: var(--text);
    background: var(--bg);
    border: 1px solid var(--line);
    padding: 0.3rem 0.45rem;
    min-width: 18rem;
  }

  select {
    min-width: 12rem;
  }

  .refresh-select {
    min-width: 7rem;
  }

  .settings button {
    font: inherit;
    font-size: 0.85rem;
    letter-spacing: 0.1em;
    text-transform: uppercase;
    color: var(--accent);
    background: transparent;
    border: 1px solid var(--accent-dim);
    padding: 0.35rem 0.7rem;
    cursor: pointer;
  }

  .hint {
    margin: 0;
    flex: 1 1 100%;
    font-size: 0.8rem;
    color: var(--dim);
  }

  main {
    padding: 0.9rem;
  }

  .grid {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 0.7rem;
    align-items: stretch;
  }

  .empty {
    color: var(--dim);
    font-size: 1.05rem;
    padding: 2rem 0;
  }

  @media (max-width: 1500px) {
    .grid {
      grid-template-columns: repeat(2, 1fr);
    }
  }

  @media (max-width: 900px) {
    .grid {
      grid-template-columns: 1fr;
    }
  }
</style>
