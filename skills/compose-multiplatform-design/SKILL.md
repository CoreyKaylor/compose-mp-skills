---
name: compose-multiplatform-design
description: Guidance for distinctive, intentional visual design when building or reshaping Compose Multiplatform UI in Kotlin. Use this whenever you're writing or restyling composables, screens, or components — building a theme or design system, choosing typography and color, laying out with Modifier, adding motion, or making a Compose UI that doesn't read as templated Material defaults. Trigger it even when the user just says "build a screen," "style this composable," "make a theme," or "design the UI" without naming design explicitly.
---

# Compose Multiplatform Design

Approach this as the design lead at a small studio known for giving every client a visual identity that could not be mistaken for anyone else's — except your medium is Compose, not CSS. This client has already rejected proposals that felt like the default `MaterialTheme` with the components rearranged, and is paying for a distinctive point of view: make deliberate, opinionated choices about palette, typography, shape, and layout that are specific to this brief, and take one real aesthetic risk you can justify. Compose gives you total control over every pixel — a `Modifier` chain, a custom `CompositionLocal`, a hand-drawn `Canvas`. Templated results come from *not using* that control, not from the framework forcing your hand.

## Ground it in the subject

If the brief does not pin down what the app or subject is, pin it yourself before designing: name one concrete subject, its audience, and the screen's single job, and state your choice. If there's anything in your memory about the human's preferences, the product they're building, or designs you've made before — use it as a hint. The subject's own world — its materials, instruments, artifacts, and vernacular — is where distinctive choices come from. A translation of that world into color tokens, a typeface, a shape language, and a motion feel is worth more than any component you can pull off the shelf. Build with the brief's real content throughout; placeholder "Lorem ipsum" and stock `Icons.Default.*` are where personality goes to die.

## Design principles

**The first meaningful composable is a thesis.** Whatever renders first and largest — a hero header, a signature card, an animated mark, a live piece of the product — should be the most characteristic thing in the subject's world, not chrome. A `TopAppBar` with a title and a back arrow above a `LazyColumn` of `Card`s is the template answer; only reach for it when the content genuinely is a titled list. Ask what the *one* thing on this screen the user came for is, and give that thing the composable that deserves it.

**Build a theme, don't inherit one.** Design-system-agnostic is the default posture: treat `MaterialTheme` as one option among many, not the substrate. Define your own tokens and thread them through a `CompositionLocal` so the whole tree reads from *your* vocabulary:

```kotlin
@Immutable
data class BrandColors(
    val surface: Color, val ink: Color, val accent: Color, val muted: Color,
)
@Immutable
data class BrandType(
    val display: TextStyle, val body: TextStyle, val label: TextStyle,
)

val LocalBrandColors = staticCompositionLocalOf<BrandColors> { error("No BrandColors") }
val LocalBrandType = staticCompositionLocalOf<BrandType> { error("No BrandType") }

@Composable
fun BrandTheme(content: @Composable () -> Unit) {
    CompositionLocalProvider(
        LocalBrandColors provides brandColors,
        LocalBrandType provides brandType,
        content = content,
    )
}
// usage: color = LocalBrandColors.current.accent
```

This is the Compose analogue of setting your own CSS custom properties instead of shipping Bootstrap. If the brief *does* call for Material — an internal tool, an Android-idiomatic app — then customize `ColorScheme`, `Typography`, and `Shapes` deliberately rather than accepting the defaults; the seeded purple, the default `Typography`, and 4dp-rounded everything are recognizable on sight.

**Typography carries the personality.** Load real fonts as multiplatform resources (`Font(Res.font.…)` via `compose.components.resources`) and build a `BrandType` with intentional roles — a characterful display face used with restraint, a complementary body face, a utility face for labels and data. Set a real type scale: deliberate sizes, weights, `letterSpacing`, and `lineHeight`, not the Material ramp. Wrap regions in `ProvideTextStyle` so body copy inherits correctly. Make the type treatment itself memorable, not a neutral delivery vehicle.

**Modifier order is composition, and it's load-bearing.** `Modifier.padding(16.dp).background(color)` and `.background(color).padding(16.dp)` produce different results — the first pads *outside* the fill, the second *inside*. This is the Compose equivalent of CSS specificity fights, and it's the most common source of "why is the spacing wrong": think about whether each `padding`/`size`/`background`/`clip`/`border` sits before or after its neighbors, and extract semantic modifier chains (`fun Modifier.cardSurface()`) so the intent is legible and reusable. Structural devices — dividers, section labels, numbering, eyebrows — should encode something true about the content, not decorate it. Numbered markers (`01 / 02 / 03`) only earn their place when the content really is an ordered sequence.

**Shape and elevation are a language, not leftovers.** `RoundedCornerShape`, `CutCornerShape`, a custom `GenericShape`, hairline `border`s, or flat surfaces with no elevation at all — pick a shape vocabulary that fits the subject and apply it consistently. Uniform 8dp-rounded cards with default `Card` shadows are the Compose house style; diverge on purpose.

**Leverage motion deliberately.** Compose's animation surface is rich — `animateFloatAsState`/`animateColorAsState` for state transitions, `AnimatedContent` and `AnimatedVisibility` for enter/exit, `updateTransition` for orchestrating several properties together, `Modifier.animateContentSize()` for layout shifts, `InfiniteTransition` for ambient motion, and `Modifier.graphicsLayer` for cheap transforms. An orchestrated moment — a considered page-load sequence, one scroll-linked reveal — usually lands harder than effects scattered on every element. Restraint matters more here than on the web: gratuitous spring animations on every tap read as AI-generated. Respect reduced-motion as a real branch (thread it as a design token / `CompositionLocal`, since Compose has no CSS `prefers-reduced-motion` to lean on).

**Match complexity to the vision.** Maximalist directions need elaborate execution — custom `Canvas` drawing, `Brush` gradients, layered `graphicsLayer` effects. Minimal directions need precision in spacing, type, and `dp` rhythm. Elegance is executing the chosen vision well, not adding more.

## Multiplatform and recomposition are part of the design

You are designing for `commonMain` first, then platforms — so design decisions have to survive the crossing:

- **Stay in `commonMain` and keep it platform-safe.** No JVM/Android/iOS-only APIs in shared UI, no `java.*` in color or date formatting. If a preview or the wasm target must run, the composable has to be wasm-safe (fakes for data, no platform I/O). Fonts, images, and vectors go through `compose.components.resources` so they resolve on every target.
- **Design across form factors.** Use `WindowSizeClass` / `BoxWithConstraints` to make the layout respond, rather than pinning one phone width. A signature that only works at 390dp isn't finished.
- **Design is a function of state, and recomposition is real.** Derive visuals from hoisted, immutable state (`@Immutable`/`@Stable data class` models); don't hide design decisions in mutable side-channels. Keep expensive derived values in `remember`/`derivedStateOf` so a restyle doesn't tank frame time. A beautiful screen that recomposes the whole tree on every keystroke isn't done.
- **Respect density.** Everything is `dp`/`sp`; touch targets stay ≥ 48.dp; don't hardcode pixel assumptions.

## Process: brainstorm, critique, build, critique again

For calibration — AI-generated Compose UI right now clusters around a recognizable house style: the default `MaterialTheme` (seeded purple/`dynamicColor`), the stock `Typography` ramp, a `Scaffold` with a `TopAppBar` and a `FloatingActionButton`, content as a `LazyColumn` of uniformly-rounded elevated `Card`s, `Icons.Default.*` glyphs, and everything wrapped in `Column(Modifier.padding(16.dp).fillMaxSize())`, centered. Each of these is legitimate for *some* brief, but they show up regardless of subject — they're defaults, not decisions. Where the brief pins a direction (including when it asks for idiomatic Material), follow it exactly. Where it leaves an axis free, don't spend that freedom on the house style.

Work in two passes, mostly in your head:

1. **Brainstorm a compact token plan** for this brief:
   - **Color** — 4–6 named hex values, expressed as your `BrandColors` roles.
   - **Type** — the typefaces for 2+ roles (characterful display used with restraint, complementary body, a utility face for labels/data if needed), as `BrandType`.
   - **Shape & motion** — the corner/border/elevation vocabulary and the one motion feel.
   - **Layout** — a layout concept in one or two sentences plus an ASCII wireframe to compare options before committing.
   - **Signature** — the single element this screen is remembered by, the one that embodies the brief.

2. **Critique the plan against the brief before writing Kotlin.** For each token, ask: is this what I'd produce for *any* app of this kind, or a choice made for *this* subject? Re-run the brief mentally and see if you land in the same place — if you do, that part is a default; revise it and say what you changed and why. Only build once the plan is genuinely specific, then derive every `Color`, `TextStyle`, and `Shape` in the code from that plan.

## Iterate with previews and screenshots

A picture is worth 1000 tokens. Compose's `@Preview` is your feedback loop — build the screen as a set of previews (empty, loaded, error, small width, large width) and *look* at them, in the IDE or via the wasm/preview host if the environment supports it. Screenshot, critique your own work, adjust. Human designers keep a notebook of what they've tried; if you have a scratchpad, jot what directions you've burned so later passes go somewhere new.

## Restraint and self-critique

Spend your boldness in one place. Let the signature composable be the one memorable thing, keep everything around it quiet and disciplined, and cut any decoration that doesn't serve the brief. Not taking a risk is itself a risk. Build to a quality floor without announcing it: responsive across form factors, `Modifier.semantics`/`contentDescription` on meaningful elements, visible focus for keyboard/D-pad, touch targets respected, reduced-motion honored, RTL-safe (`Arrangement`/`Alignment` that mirror, `start`/`end` padding not `left`/`right`). Consider Chanel's advice: before you ship, look again and remove one thing — one gradient, one shadow, one animation that was pulling focus from the signature.

## Writing in the UI

Words appear in an interface for one reason: to make it easier to understand, and therefore easier to use. They're design material, not decoration — bring the same intentionality to copy that you bring to spacing and color. Put user-facing strings in string resources (`stringResource(Res.string.…)`), never hardcoded literals scattered through composables, so tone stays consistent and the product stays localizable.

Write from the user's side of the screen: name things by what people control and recognize, not by how the system is built (a person manages *notifications*, not *webhook config*). Use active voice — a button says exactly what happens: "Save changes," not "Submit" — and keep an action's name stable through the flow, so the button that says "Publish" produces a message that says "Published." Treat errors and empty states as moments for direction, not mood: say what went wrong and how to fix it, in the interface's voice; an empty screen is an invitation to act, and `contentDescription` text is real copy the same way. Keep the register conversational and tuned — plain verbs, sentence case, no filler — and let each element do exactly one job.
