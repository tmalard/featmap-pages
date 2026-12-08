<script lang="ts">
  type Cell =
    | { kind: 'terminal' | 'step'; text: string }
    | { kind: 'consequence'; text: string; inner: string };
  type Row = (Cell | null)[];
  type Page = { header: string; rows: Row[] };

  const WIDTH = 220;
  const step = (text: string): Cell => ({ kind: 'step', text });
  const end = (text: string): Cell => ({ kind: 'terminal', text });
  const cons = (text: string, inner: string): Cell => ({ kind: 'consequence', text, inner });

  let title = $state('Incident playbook');
  let headers = $state(['Investigate', 'Act', 'Outcome']); // columns 2+, shared by all pages
  let pages = $state<Page[]>([
    { header: 'Database alerts', rows: [
      [step('Latency spike'), step('Check slow queries'), null, cons('Restart primary', 'All open connections drop')],
      [step('Disk 90% full'), null, end('Expand volume'), null]
    ] },
    { header: 'Network alerts', rows: [
      [step('Packet loss'), cons('Fail over region', 'Lagging writes may be lost'), null, null],
      [end('Single blip'), null, null, null]
    ] }
  ]);
  // One list per column (including the first). Not part of the stack.
  let questions = $state<string[][]>([['Who was paged?'], ['What changed?', 'Can we reproduce it?'], ['Is it reversible?'], []]);

  let current = $state(0);
  let dir = $state(0);
  const qRows = $derived(Math.max(...questions.map((q) => q.length)) + 1);
  const emptyRow = (): Row => Array(headers.length + 1).fill(null);

  function go(delta: number) {
    const next = current + delta;
    if (next < 0 || next >= pages.length) return;
    dir = delta;
    current = next;
  }

  function addColumn() {
    headers.push('New column');
    pages.forEach((p) => p.rows.forEach((r) => r.push(null)));
    questions.push([]);
  }

  function addPage() {
    pages.push({ header: 'New page', rows: [emptyRow()] });
    go(pages.length - 1 - current);
  }

  // A step connects to the next filled cell on its right, across any gaps.
  function links(row: Row) {
    let open = false;
    return row.map((cell, c) => {
      const later = row.slice(c + 1).some(Boolean);
      const link = {
        into: !!cell && open,
        through: !cell && open && later,
        out: cell?.kind === 'step',
        dangling: cell?.kind === 'step' && !later
      };
      if (cell) open = cell.kind === 'step';
      return link;
    });
  }

  // Cell editor
  let dialog: HTMLDialogElement;
  let draft = $state({ r: 0, c: 0, kind: 'terminal' as Cell['kind'], text: '', inner: '' });
  const valid = $derived(!!draft.text.trim() && (draft.kind !== 'consequence' || !!draft.inner.trim()));

  function edit(r: number, c: number) {
    const cell = pages[current].rows[r][c];
    draft = {
      r, c,
      kind: cell?.kind ?? 'terminal',
      text: cell?.text ?? '',
      inner: cell?.kind === 'consequence' ? cell.inner : ''
    };
    dialog.showModal();
  }

  function save(e: SubmitEvent) {
    e.preventDefault();
    if (!valid) return;
    const { r, c, kind } = draft;
    const text = draft.text.trim();
    pages[current].rows[r][c] =
      kind === 'consequence' ? { kind, text, inner: draft.inner.trim() } : { kind, text };
    dialog.close();
  }

  function clearCell() {
    pages[current].rows[draft.r][draft.c] = null;
    dialog.close();
  }

  // Horizontal trackpad scroll, shift+wheel, or swipe on the first column flips the stack.
  function stackGestures(node: HTMLElement) {
    let armed = true;
    let quiet: ReturnType<typeof setTimeout>;
    let startX: number | null = null;
    const onStack = (e: Event) => !!(e.target as Element).closest('[data-stack]');

    function wheel(e: WheelEvent) {
      if (!onStack(e) || (!e.shiftKey && Math.abs(e.deltaX) <= Math.abs(e.deltaY))) return;
      e.preventDefault();
      const delta = e.deltaX || e.deltaY;
      clearTimeout(quiet);
      quiet = setTimeout(() => (armed = true), 150); // one flip per gesture
      if (armed && Math.abs(delta) > 10) {
        armed = false;
        go(Math.sign(delta));
      }
    }
    const down = (e: PointerEvent) => {
      startX = e.pointerType !== 'mouse' && onStack(e) ? e.clientX : null;
    };
    const up = (e: PointerEvent) => {
      if (startX !== null && Math.abs(e.clientX - startX) > 50) go(e.clientX < startX ? 1 : -1);
      startX = null;
    };

    node.addEventListener('wheel', wheel, { passive: false });
    node.addEventListener('pointerdown', down);
    node.addEventListener('pointerup', up);
    return {
      destroy() {
        clearTimeout(quiet);
        node.removeEventListener('wheel', wheel);
        node.removeEventListener('pointerdown', down);
        node.removeEventListener('pointerup', up);
      }
    };
  }

  function focusIfEmpty(node: HTMLTextAreaElement, value: string) {
    if (!value) node.focus();
  }
</script>

<main>
  <input class="title" bind:value={title} aria-label="Table title" />
  <div class="toolbar">
    <button onclick={() => pages[current].rows.push(emptyRow())}>Add row</button>
    <button onclick={addColumn}>Add column</button>
    <button onclick={addPage}>Add stack page</button>
  </div>

  <div class="scroll" use:stackGestures>
    <table style:width="{(headers.length + 1) * WIDTH}px">
      <thead>
        <tr>
          <th data-stack>
            <div class="nav">
              <button onclick={() => go(-1)} disabled={current === 0} aria-label="Previous page">‹</button>
              <input bind:value={pages[current].header} aria-label="First column header" />
              <button onclick={() => go(1)} disabled={current === pages.length - 1} aria-label="Next page">›</button>
            </div>
            <small>{current + 1} of {pages.length}</small>
          </th>
          {#each headers as _, i}
            <th><input bind:value={headers[i]} aria-label="Column header" /></th>
          {/each}
        </tr>
      </thead>

      {#key current}
        <tbody class:fwd={dir > 0} class:back={dir < 0}>
          {#each pages[current].rows as row, r}
            {@const rowLinks = links(row)}
            <tr>
              {#each row as cell, c}
                {@const link = rowLinks[c]}
                <td data-stack={c === 0 || undefined}>
                  {#if link.into}<i class="line in"></i>{/if}
                  {#if link.through}<i class="line through"></i>{/if}
                  {#if link.out}<i class="line out" class:dangling={link.dangling}></i>{/if}
                  {#if cell}
                    <button class="node {cell.kind}" onclick={() => edit(r, c)}>
                      <span>{cell.text}</span>
                      {#if cell.kind === 'consequence'}<span class="inner">{cell.inner}</span>{/if}
                    </button>
                  {:else}
                    <button class="empty" class:passing={link.through} onclick={() => edit(r, c)} aria-label="Add cell">+</button>
                  {/if}
                </td>
              {/each}
            </tr>
          {/each}
        </tbody>
      {/key}

      <tbody>
        <tr><th class="bank" colspan={headers.length + 1}><span>Question bank</span></th></tr>
        {#each { length: qRows }, r}
          <tr>
            {#each questions as list, c}
              <td>
                {#if r < list.length}
                  <textarea
                    rows="2"
                    placeholder="Type a question"
                    aria-label="Question"
                    bind:value={questions[c][r]}
                    use:focusIfEmpty={questions[c][r]}
                    onblur={() => { if (!questions[c][r]?.trim()) questions[c].splice(r, 1); }}
                  ></textarea>
                {:else if r === list.length}
                  <button class="empty" onclick={() => questions[c].push('')}>Add question</button>
                {/if}
              </td>
            {/each}
          </tr>
        {/each}
      </tbody>
    </table>
  </div>
</main>

<dialog bind:this={dialog}>
  <form onsubmit={save}>
    <label>Text <textarea rows="2" bind:value={draft.text} required></textarea></label>
    <fieldset>
      <legend>State</legend>
      <label><input type="radio" bind:group={draft.kind} value="terminal" /> Terminal</label>
      <label><input type="radio" bind:group={draft.kind} value="step" /> Step</label>
      <label><input type="radio" bind:group={draft.kind} value="consequence" /> Consequence</label>
    </fieldset>
    {#if draft.kind === 'consequence'}
      <label>Inner text (required) <textarea rows="2" bind:value={draft.inner} required></textarea></label>
    {/if}
    <div class="actions">
      <button type="button" onclick={clearCell}>Clear cell</button>
      <button type="button" onclick={() => dialog.close()}>Cancel</button>
      <button type="submit" disabled={!valid}>Save cell</button>
    </div>
  </form>
</dialog>

<style>
  :global(:root) {
    color-scheme: light dark;
    --bg: light-dark(#f3f6f8, #14202b);
    --sheet: light-dark(#ffffff, #1b2a37);
    --head: light-dark(#e4ebf0, #243748);
    --ink: light-dark(#17293a, #e6eef4);
    --rule: light-dark(#cbd6de, #35495b);
    --link: light-dark(#0b7285, #5cc8d7);
    --cons: light-dark(#a8326b, #f08cbc);
  }
  :global(body) { margin: 0; background: var(--bg); color: var(--ink); font: 14px/1.4 'IBM Plex Sans', system-ui, sans-serif; }
  main { padding: 24px; }
  input, textarea, button { font: inherit; color: inherit; }
  button { cursor: pointer; background: var(--sheet); border: 1px solid var(--rule); border-radius: 4px; padding: 4px 10px; }
  button:disabled { opacity: 0.35; cursor: default; }
  .title { font-size: 28px; font-weight: 600; border: 0; background: none; width: 100%; }
  .toolbar { display: flex; flex-wrap: wrap; gap: 8px; margin: 8px 0 16px; }

  .scroll { overflow-x: auto; max-width: max-content; border: 1px solid var(--rule); background: var(--sheet); }
  table { table-layout: fixed; border-collapse: separate; border-spacing: 0; }
  th, td { width: 220px; box-sizing: border-box; border-right: 1px solid var(--rule); border-bottom: 1px solid var(--rule); background: var(--sheet); }
  th { background: var(--head); padding: 8px; text-align: left; }
  th input { width: 100%; min-width: 0; border: 0; background: none; font-weight: 600; }
  td { position: relative; padding: 10px 16px; vertical-align: top; overflow-wrap: anywhere; }
  th:first-child, td:first-child { position: sticky; left: 0; z-index: 2; box-shadow: 3px 0 0 var(--rule); }
  [data-stack] { touch-action: pan-y; }
  .nav { display: flex; align-items: center; gap: 4px; }
  small { display: block; text-align: center; }

  .node, .empty { display: block; width: 100%; min-height: 40px; }
  .node { text-align: left; white-space: pre-wrap; border: 2px solid var(--link); }
  .node span { display: block; }
  .terminal { border-color: var(--ink); border-right-width: 7px; }
  .consequence { border: 3px double var(--cons); }
  .inner { margin-top: 8px; padding: 6px 8px; border-left: 3px solid var(--cons); background: var(--head); }
  .empty { border: 1px dashed transparent; background: none; opacity: 0.6; }
  .empty:hover, .empty:focus-visible { border-color: var(--rule); }
  .passing { color: transparent; }

  /* connectors sit at a fixed height so they line up across cells */
  .line { position: absolute; top: 29px; height: 2px; background: var(--link); pointer-events: none; }
  .in { left: -1px; width: 17px; }
  .in::after { content: ''; position: absolute; right: 0; top: -4px; border: 5px solid transparent; border-right: 0; border-left: 7px solid var(--link); }
  .through { left: -1px; right: -1px; }
  .out { right: -1px; width: 17px; }
  .dangling { background: none; border-top: 2px dashed var(--cons); height: 0; }

  .fwd td > * { animation: fwd 0.2s ease-out; }
  .back td > * { animation: back 0.2s ease-out; }
  @keyframes fwd { from { opacity: 0; transform: translateX(20px); } }
  @keyframes back { from { opacity: 0; transform: translateX(-20px); } }
  @media (prefers-reduced-motion: reduce) { td > * { animation: none !important; } }

  .bank { border-top: 3px solid var(--ink); }
  .bank span { position: sticky; left: 8px; }
  td textarea { width: 100%; box-sizing: border-box; resize: vertical; background: none; border: 1px solid var(--rule); }

  dialog { width: min(360px, 90vw); background: var(--sheet); color: var(--ink); border: 1px solid var(--rule); border-radius: 8px; }
  form, form > label { display: flex; flex-direction: column; gap: 6px; }
  form { gap: 14px; }
  fieldset { display: flex; flex-wrap: wrap; gap: 10px; border: 1px solid var(--rule); }
  .actions { display: flex; justify-content: flex-end; gap: 8px; }
</style>
