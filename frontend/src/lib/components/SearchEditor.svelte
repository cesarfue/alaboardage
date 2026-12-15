<script lang="ts">
  import { ArrowLeft, ArrowRight, Trash2, X } from "@lucide/svelte";

  let {
    name = $bindable(""),
    terms = $bindable<string[]>([]),
    location = $bindable(""),
    title,
    submitLabel,
    onMoveLeft,
    onMoveRight,
    onDelete,
    onSubmit,
    onClose,
  }: {
    name?: string;
    terms?: string[];
    location?: string;
    title: string;
    submitLabel: string;
    onMoveLeft?: () => void;
    onMoveRight?: () => void;
    onDelete?: () => void;
    onSubmit: (v: {
      name: string;
      queries: string[];
      locations: string[];
    }) => void;
    onClose: () => void;
  } = $props();

  let draft = $state("");

  const canSubmit = $derived(
    name.trim().length > 0 && terms.length > 0 && location.trim().length > 0,
  );

  function addTerm() {
    const t = draft.trim();
    if (t && !terms.some((x) => x.toLowerCase() === t.toLowerCase()))
      terms = [...terms, t];
    draft = "";
  }

  function removeTerm(i: number) {
    terms = terms.filter((_, idx) => idx !== i);
  }

  function onDraftKeydown(e: KeyboardEvent) {
    if (e.key === "Enter" || e.key === ",") {
      e.preventDefault();
      addTerm();
    } else if (e.key === "Backspace" && draft === "" && terms.length > 0) {
      terms = terms.slice(0, -1);
    }
  }

  function submit() {
    const t = draft.trim();
    const finalTerms =
      t && !terms.some((x) => x.toLowerCase() === t.toLowerCase())
        ? [...terms, t]
        : terms;
    if (
      name.trim().length === 0 ||
      finalTerms.length === 0 ||
      location.trim().length === 0
    )
      return;
    terms = finalTerms;
    draft = "";
    onSubmit({
      name: name.trim(),
      queries: finalTerms.map((x) => x.trim()).filter(Boolean),
      locations: [location.trim()],
    });
  }
</script>

<div
  class="pointer-events-auto w-[min(360px,calc(100vw-1.5rem))] flex flex-col gap-4 rounded-xl bg-background shadow-panel p-4"
>
  <div class="flex items-center justify-between">
    <h2 class="font-semibold text-sm">{title}</h2>
    <button
      onclick={onClose}
      aria-label="Fermer"
      class="text-muted-foreground hover:text-foreground"
    >
      <X size={16} />
    </button>
  </div>

  {#snippet field(id: string, label: string)}
    <label
      for={id}
      class="text-xs font-medium text-muted-foreground uppercase tracking-wide"
    >
      {label}
    </label>
  {/snippet}

  <section class="flex flex-col gap-2">
    {@render field("search-name", "Nom")}
    <input
      id="search-name"
      type="text"
      bind:value={name}
      placeholder="Développeur à Paris"
      class="border rounded-lg px-3 py-2 text-sm outline-none focus:ring-2 focus:ring-ring"
      onkeydown={(e) => e.key === "Enter" && submit()}
    />
  </section>

  <section class="flex flex-col gap-2">
    {@render field("search-query", "Intitulés acceptés")}
    {#if terms.length > 0}
      <div class="flex flex-wrap gap-1.5">
        {#each terms as term, i (term)}
          <span
            class="inline-flex items-center gap-1 rounded-full bg-muted px-2 py-0.5 text-xs"
          >
            {term}
            <button
              type="button"
              onclick={() => removeTerm(i)}
              aria-label={`Retirer ${term}`}
              class="text-muted-foreground hover:text-foreground"
            >
              <X size={12} />
            </button>
          </span>
        {/each}
      </div>
    {/if}
    <input
      id="search-query"
      type="text"
      bind:value={draft}
      placeholder="DevOps, puis Entrée pour ajouter…"
      class="border rounded-lg px-3 py-2 text-sm outline-none focus:ring-2 focus:ring-ring"
      onkeydown={onDraftKeydown}
      onblur={addTerm}
    />
    <p class="text-xs text-muted-foreground">
      Une offre est retenue si son intitulé contient l'un de ces termes.
    </p>
  </section>

  <section class="flex flex-col gap-2">
    {@render field("search-location", "Ville")}
    <input
      id="search-location"
      type="text"
      bind:value={location}
      placeholder="Paris"
      class="border rounded-lg px-3 py-2 text-sm outline-none focus:ring-2 focus:ring-ring"
      onkeydown={(e) => e.key === "Enter" && submit()}
    />
  </section>

  {#if onMoveLeft || onMoveRight}
    <div class="flex items-center gap-2 text-sm">
      <span class="flex-1 text-muted-foreground">Position de l'onglet</span>
      <button
        onclick={() => onMoveLeft?.()}
        disabled={!onMoveLeft}
        aria-label="Déplacer l'onglet vers la gauche"
        title="Déplacer vers la gauche"
        class="border rounded-lg p-2 hover:bg-muted disabled:opacity-40 disabled:cursor-not-allowed"
      >
        <ArrowLeft size={14} />
      </button>
      <button
        onclick={() => onMoveRight?.()}
        disabled={!onMoveRight}
        aria-label="Déplacer l'onglet vers la droite"
        title="Déplacer vers la droite"
        class="border rounded-lg p-2 hover:bg-muted disabled:opacity-40 disabled:cursor-not-allowed"
      >
        <ArrowRight size={14} />
      </button>
    </div>
  {/if}

  <button
    onclick={submit}
    disabled={!canSubmit}
    class="rounded-lg bg-primary text-primary-foreground px-3 py-2 text-sm font-medium
           hover:bg-primary/90 transition-colors disabled:opacity-50 disabled:cursor-not-allowed"
  >
    {submitLabel}
  </button>

  {#if onDelete}
    <button
      onclick={() => onDelete?.()}
      class="flex items-center justify-center gap-2 rounded-lg border px-3 py-2 text-sm
             text-destructive hover:bg-destructive/10 transition-colors"
    >
      <Trash2 size={14} />
      Supprimer cette recherche
    </button>
  {/if}
</div>
