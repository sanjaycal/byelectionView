<script>
  import { partyColor, contrastText, formatNumber, formatPct, formatDelta, compareKey, MARK_MIN_PCT } from '../format.js'
  import { abbreviateParty, barContrast, shortenIfNeeded } from '../partyLabel.js'

  let { riding, previous, polls, onclose } = $props()

  const previousByKey = $derived(
    new Map((previous?.candidates ?? []).map((c) => [compareKey(c), c]))
  )
  const currentByKey = $derived(
    new Map(riding.candidates.map((c) => [compareKey(c), c]))
  )

  function swing(candidate) {
    const before = previousByKey.get(compareKey(candidate))
    if (!before) return null
    return candidate.pct - before.pct
  }

  function onkeydown(event) {
    if (event.key === 'Escape') onclose()
  }
</script>

<svelte:window {onkeydown} />

<div
  class="overlay"
  role="presentation"
  onclick={(event) => {
    if (event.target === event.currentTarget) onclose()
  }}
>
  <div class="modal" role="dialog" aria-modal="true" tabindex="-1" aria-label={riding.displayName}>
    <header>
      <h2>{riding.displayName}</h2>
      <div class="meta">
        <span class="tag">{riding.type}</span>
      </div>
      <button class="close" type="button" onclick={onclose} aria-label="Close">X</button>
    </header>

    <div class="columns">
      <section class="col">
        <h3>Current results</h3>
        <p class="sub">by-election &mdash; {riding.type}</p>
        <div class="rows">
          <div class="head">
            <span>Candidate</span>
            <span class="num votes">Votes</span>
            <span class="num pct">%</span>
            <span class="num delta">vs 2025</span>
          </div>
          {#each riding.candidates as candidate, i (candidate.surname + candidate.party)}
            {@const delta = swing(candidate)}
            {@const mark = previousByKey.get(compareKey(candidate))?.pct}
            {@const colour = partyColor(candidate.party)}
            <div
              class="row"
              use:barContrast
              style="--pct:{candidate.pct}%; --party:{colour}; --on-fill:{contrastText(colour)}"
            >
              <span class="who" use:shortenIfNeeded>
                <span class="cname bar-wrap" data-on-bar>
                  <span class="bar-under">{candidate.name}</span>
                  <span class="bar-over" aria-hidden="true">{candidate.name}</span>
                </span>
                <span class="cparty bar-wrap" data-on-bar>
                  <span class="bar-under">
                    <span class="full">{candidate.party}</span>
                    <span class="abbr">{abbreviateParty(candidate.party)}</span>
                  </span>
                  <span class="bar-over" aria-hidden="true">
                    <span class="full">{candidate.party}</span>
                    <span class="abbr">{abbreviateParty(candidate.party)}</span>
                  </span>
                </span>
              </span>
              <span class="num votes bar-wrap" data-on-bar>
                <span class="bar-under">{formatNumber(candidate.votes)}</span>
                <span class="bar-over" aria-hidden="true">{formatNumber(candidate.votes)}</span>
              </span>
              <span class="num pct bar-wrap" data-on-bar>
                <span class="bar-under">{formatPct(candidate.pct)}</span>
                <span class="bar-over" aria-hidden="true">{formatPct(candidate.pct)}</span>
              </span>
              <span class="num delta bar-wrap" data-on-bar class:up={delta > 0} class:down={delta < 0}>
                <span class="bar-under">{formatDelta(delta)}</span>
                <span class="bar-over" aria-hidden="true">{formatDelta(delta)}</span>
              </span>
              {#if mark != null && mark >= MARK_MIN_PCT}
                <span
                  class="marker"
                  style="left:{mark}%"
                  title="2025 general election: {formatPct(mark)}"
                >
                  <span class="tri tri-top" data-on-bar></span>
                  <span class="tri tri-bottom" data-on-bar></span>
                </span>
              {/if}
            </div>
          {/each}
        </div>
        <dl class="foot-stats">
          <div><dt>Ballots cast</dt><dd>{formatNumber(riding.totalBallots)}</dd></div>
          <div><dt>Rejected</dt><dd>{formatNumber(riding.rejected)}</dd></div>
          <div><dt>Valid votes</dt><dd>{formatNumber(riding.totalBallots - riding.rejected)}</dd></div>
          {#if polls?.electors}
            <div><dt>Turnout</dt><dd>{formatPct((riding.totalBallots / polls.electors) * 100)}</dd></div>
            <div><dt>Electors</dt><dd>{formatNumber(polls.electors)}</dd></div>
          {/if}
          {#if polls}
            <div><dt>Polls reporting</dt><dd>{formatNumber(polls.reporting)} of {formatNumber(polls.total)} ({formatPct(polls.pct)})</dd></div>
          {/if}
        </dl>
      </section>

      <section class="col">
        <h3>Previous results</h3>
        <p class="sub">2025 federal general election</p>
        {#if previous}
          <div class="rows">
            <div class="head">
              <span>Candidate</span>
              <span class="num votes">Votes</span>
              <span class="num pct">%</span>
            </div>
            {#each previous.candidates as candidate, i (candidate.surname + candidate.party)}
              {@const mark = currentByKey.get(compareKey(candidate))?.pct}
              {@const colour = partyColor(candidate.party)}
              <div
                class="row"
                use:barContrast
                style="--pct:{candidate.pct}%; --party:{colour}; --on-fill:{contrastText(colour)}"
              >
                <span class="who" use:shortenIfNeeded>
                  <span class="cname bar-wrap" data-on-bar>
                    <span class="bar-under">{candidate.name}</span>
                    <span class="bar-over" aria-hidden="true">{candidate.name}</span>
                  </span>
                  <span class="cparty bar-wrap" data-on-bar>
                    <span class="bar-under">
                      <span class="full">{candidate.party}</span>
                      <span class="abbr">{abbreviateParty(candidate.party)}</span>
                    </span>
                    <span class="bar-over" aria-hidden="true">
                      <span class="full">{candidate.party}</span>
                      <span class="abbr">{abbreviateParty(candidate.party)}</span>
                    </span>
                  </span>
                </span>
                <span class="num votes bar-wrap" data-on-bar>
                  <span class="bar-under">{formatNumber(candidate.votes)}</span>
                  <span class="bar-over" aria-hidden="true">{formatNumber(candidate.votes)}</span>
                </span>
                <span class="num pct bar-wrap" data-on-bar>
                  <span class="bar-under">{formatPct(candidate.pct)}</span>
                  <span class="bar-over" aria-hidden="true">{formatPct(candidate.pct)}</span>
                </span>
                {#if mark != null && mark >= MARK_MIN_PCT}
                  <span
                    class="marker"
                    style="left:{mark}%"
                    title="by-election: {formatPct(mark)}"
                  >
                    <span class="tri tri-top" data-on-bar></span>
                    <span class="tri tri-bottom" data-on-bar></span>
                  </span>
                {/if}
              </div>
            {/each}
          </div>
          <dl class="foot-stats">
            <div><dt>Ballots cast</dt><dd>{formatNumber(previous.ballotsCast)}</dd></div>
            <div><dt>Rejected</dt><dd>{formatNumber(previous.rejected)}</dd></div>
            <div><dt>Valid votes</dt><dd>{formatNumber(previous.totalValid)}</dd></div>
            <div><dt>Turnout</dt><dd>{formatPct(previous.turnout)}</dd></div>
            <div><dt>Electors</dt><dd>{formatNumber(previous.eligible)}</dd></div>
          </dl>
        {:else}
          <p class="empty">No 2025 results on file for this riding.</p>
        {/if}
      </section>
    </div>
  </div>
</div>

<style>
  .overlay {
    position: fixed;
    inset: 0;
    background: rgba(40, 45, 42, 0.45);
    display: flex;
    align-items: center;
    justify-content: center;
    padding: 1.5rem;
    z-index: 20;
  }

  .modal {
    width: min(1500px, 100%);
    max-height: 90vh;
    overflow: auto;
    background: var(--bg);
    border: 1px solid var(--accent-dim);
    box-shadow: 0 0 0 1px rgba(0, 0, 0, 0.12), 0 24px 60px rgba(0, 0, 0, 0.25);
  }

  header {
    display: flex;
    align-items: center;
    gap: 1rem;
    padding: 0.75rem 1.2rem;
    border-bottom: 1px solid var(--line);
    background: var(--panel);
    position: sticky;
    top: 0;
    /* The candidate rows are position: relative with opaque gradient
       backgrounds and come later in the DOM, so without a z-index they
       paint over the header while the modal scrolls (only visible on
       short screens, where the modal content overflows and scrolls).
       z-index 1 covers the rows; the 2025 marker triangles are
       z-index 1 themselves and the rows do not create a stacking
       context, so the header needs 2 to clear them too. */
    z-index: 2;
  }

  header h2 {
    margin: 0;
    font-size: 1.3rem;
    letter-spacing: 0.05em;
    text-transform: uppercase;
  }

  .meta {
    display: flex;
    gap: 0.4rem;
    flex: 1;
    flex-wrap: wrap;
  }

  .tag {
    font-size: 0.78rem;
    letter-spacing: 0.1em;
    text-transform: uppercase;
    color: var(--dim);
    border: 1px solid var(--line);
    padding: 0.12rem 0.4rem;
  }

  .close {
    font: inherit;
    font-size: 1.05rem;
    color: var(--text);
    background: transparent;
    border: 1px solid var(--line);
    padding: 0.1rem 0.6rem;
    cursor: pointer;
  }

  .close:hover {
    border-color: var(--accent);
    color: var(--accent);
  }

  .columns {
    display: grid;
    grid-template-columns: 3fr 2fr;
  }

  /* Each column spans four rows of the .columns grid and inherits its
     tracks, so the candidate-list row is sized by the taller of the two
     lists and the foot stats start level in both columns even when the
     elections ran different numbers of candidates. The children must stay
     in lockstep — heading, subtitle, rows, foot stats — bump the span if a
     fifth child is added. */
  .col {
    display: grid;
    grid-row: span 4;
    grid-template-rows: subgrid;
    /* An implicit auto column would size to the max-content of the rows
       and overflow the narrower column, clipping the vote numbers; take
       exactly the available width instead. */
    grid-template-columns: minmax(0, 1fr);
    padding: 0.95rem 1.1rem 1.2rem;
    border-right: 1px solid var(--line);
    min-width: 0;
  }

  .col:last-child {
    border-right: none;
  }

  .col:last-child {
    border-right: none;
  }

  .col h3 {
    margin: 0;
    font-size: 1.25rem;
    letter-spacing: 0.14em;
    text-transform: uppercase;
    color: var(--accent);
  }

  .sub {
    margin: 0.2rem 0 0.9rem;
    font-size: 0.82rem;
    letter-spacing: 0.1em;
    text-transform: uppercase;
    color: var(--dim);
  }

  .rows {
    display: flex;
    flex-direction: column;
    gap: 0.25rem;
  }

  .head {
    display: flex;
    align-items: baseline;
    gap: 0.6rem;
    font-size: 0.8rem;
    letter-spacing: 0.12em;
    text-transform: uppercase;
    color: var(--dim);
    /* "Candidate" sits flush with the left edge of the bars below — their
       fill starts at the row edge, not at the text inset — while the right
       padding keeps the numeric headers over their columns. */
    padding: 0 0.6rem 0.5rem 0;
    border-bottom: 1px solid var(--line);
  }

  /* The candidate cell takes the same room as the rows' `.who`, so the
     columns line up with the text inside the bars. */
  .head > span:first-child {
    flex: 1 1 auto;
    min-width: 0;
  }

  .num {
    text-align: right;
    white-space: nowrap;
    flex: none;
    width: 6.5rem;
  }

  /* The "vs 2025" column is narrower than the others. */
  .num.delta {
    width: 5.5rem;
  }

  .row .pct {
    color: var(--text);
  }

  .row {
    position: relative;
    display: flex;
    align-items: center;
    gap: 0.6rem;
    min-height: 30px;
    padding: 0.2rem 0.6rem;
    overflow: hidden;
    font-size: 1.25rem;
    background: linear-gradient(
      to right,
      var(--party) 0 var(--pct),
      var(--line) var(--pct) 100%
    );
  }

  [data-on-bar]:global(.on-fill) {
    color: var(--on-fill);
  }

  [data-on-bar]:global(.straddle) {
    color: var(--text);
    text-shadow: 0 0 3px rgba(255, 255, 255, 0.9);
  }

  .who {
    display: flex;
    align-items: baseline;
    gap: 0.45rem;
    min-width: 0;
    overflow: hidden;
    flex: 1 1 auto;
  }

  .cname {
    white-space: nowrap;
    overflow: hidden;
    text-overflow: ellipsis;
    flex: 0 1 auto;
    min-width: 0;
  }

  .cname .bar-under {
    overflow: hidden;
    text-overflow: ellipsis;
  }

  .cparty {
    display: inline-block;
    font-size: 0.88rem;
    color: var(--dim);
    white-space: nowrap;
    overflow: hidden;
    flex: 0 0 auto;
    max-width: 100%;
  }

  .cparty .bar-under,
  .cparty .bar-over {
    gap: 0.35rem;
  }

  .cparty .full {
    flex: none;
  }

  .cparty .abbr {
    display: none;
  }

  .cparty:global(.is-short) .full {
    position: absolute;
    left: 0;
    top: 0;
    width: max-content;
    visibility: hidden;
  }

  .cparty:global(.is-short) .abbr {
    display: inline;
  }

  .row .delta {
    color: var(--dim);
    font-size: 1rem;
  }

  .delta.up {
    color: var(--up);
  }

  .delta.down {
    color: var(--down);
  }

  .foot-stats {
    display: grid;
    /* As many equal columns as fit, so the pairs sit on one row while
       there is room and wrap onto aligned table rows — with however many
       pairs land on each — once there is not. The minimum is what decides
       where the rows break; minmax(0, 1fr) would cram everything into one
       squeezed row instead. */
    grid-template-columns: repeat(auto-fill, minmax(8rem, 1fr));
    gap: 0.55rem 1rem;
    margin: 0.8rem 0 0;
  }

  /* The 2025 column runs five pairs to the current column's six, so it
     reaches the row edge sooner; a slightly wider minimum keeps it at
     three columns (3+2) on a full width modal instead of stranding the
     last pair alone on a second row (4+1). */
  .col:last-child .foot-stats {
    grid-template-columns: repeat(auto-fill, minmax(8.5rem, 1fr));
  }

  .foot-stats div {
    display: flex;
    flex-direction: column;
    gap: 0.1rem;
  }

  dt {
    font-size: 0.78rem;
    letter-spacing: 0.12em;
    text-transform: uppercase;
    color: var(--dim);
  }

  dd {
    margin: 0;
    font-size: 1.15rem;
  }

  .empty {
    color: var(--dim);
    font-size: 1.1rem;
  }

  @media (max-width: 1000px) {
    .columns {
      grid-template-columns: 1fr;
    }

    .col {
      border-right: none;
      border-bottom: 1px solid var(--line);
    }
  }

  /* Tall-narrow screens (phones, phone-ish windows): the fixed numeric
     columns eat nearly the whole row, so a fixed flex gap prices the
     candidate name out of what is left. Drop the row gap so the name block
     can shrink to nothing and run right up to the vote count, slim the
     numeric columns (6.5/6.5/5.5rem does not even fit a 400px row), and
     keep the columns apart with a margin the growing `.who` never has to
     pay for. The head row mirrors the rows so its column titles stay over
     the numbers. Gated on aspect ratio as well as width: a 10:18 window
     gets it at 500px wide, where a width-only gate would not fire. */
  @media (max-width: 480px), (max-aspect-ratio: 10/18) {
    .row,
    .head {
      gap: 0;
    }

    .num {
      width: 5rem;
    }

    .num.pct {
      width: 4.25rem;
    }

    .num.delta {
      width: 3.75rem;
    }

    .num + .num {
      margin-left: 0.4rem;
    }
  }
</style>
