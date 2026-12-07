---
version: alpha
name: Atrium
description: "A bone-and-ink specialty-coffee editorial system. Fraunces carries the voice of a green-buyer: warm serif authority at display sizes, near-black ink on bone paper. Jet-pack technical data (lot numbers, prices, altitudes, coordinates) set in JetBrains Mono, with verdigris green reserved for provenance facts and oxblood reserved for sentiment. The perforated lot-tag dotted line is the one recurring motif; oxblood is spent on it, on kickers, and on nothing decorative in between. Motion is limited to entrances and 200ms state changes."
source: brand.md (Atrium brand sheet)

colors:
  oxblood: "#5B1A1A"      # signature; kickers, serif italics, principles numbers, perf dots
  ember: "#C84A1F"        # CTAs and pins only; hover darkens to #a83c18
  ember-contrast: "#ffffff" # text on ember buttons only
  verdigris: "#4A6B5E"    # provenance data: altitude, coordinates, bags remaining, ship window
  ink: "#16110E"          # body text, headings, borders on hover-fill
  bone: "#F2EDE5"         # page background, band sections
  paper: "#FAF6EE"        # cards, tier rows, hover row background
  linen: "#E8DDC9"        # hairlines, dashed rules, press section background, perf dots in card tag
  muted-text: "#4a423b"   # secondary paragraphs on bone/paper
  muted-on-linen: "#6b6157" # footer text
shadow-tokens:
  resting-button: "0 1px 0 rgba(22,17,14,.15)"
  card-hover: "0 34px 80px -30px rgba(22,17,14,.35)"
  row-hover: "0 12px 30px -18px rgba(22,17,14,.3)"

typography:
  display:
    family: Fraunces
    weight: 500
    styleRegular: "\"Fraunces\", serif"
    sizes: { h1: "clamp(40px,5.6vw,68px)", h2: "30-32px", h3: "19-26px", quote: "clamp(24px,3vw,36px), italic" }
    letterSpacing: "-0.02em on h1 only"
  body:
    family: "\"Instrument Sans\", sans-serif"
    weight: [400, 500, 600]
    base: 16px
    lede: 18px
    secondary: "14-15px"
  mono:
    family: "\"JetBrains Mono\", monospace"
    size: "11-20px (11 footer legal, 12 kickers/labels, 20-22 prices)"
    transform: uppercase for labels/numbers; letter-spacing .06em
    colorRules: "kickers in oxblood; lot numbers, coords, freshness data in verdigris; prices in ink"
  punctuation:
    - no decorative arrows on list items; hover states carry the affordance
    - em dash only in press attribution; en dash only in numeric ranges (24-48 h); place labels take commas

spacing:
  wrap: "max-width 1120px, padding 0 32px"
  section: "72px top/bottom"
  hero: "96px top, 80px bottom at desktop; 56px on mobile breakpoint 900px"
  gaps: "hero columns 64px; principles 32px row/64px column; steps 40px; tier 32px"

radii:
  card: 10px
  photoThumb: 6px
  button: 999px (pill)
  lotRow: 8px

borders:
  hairline: "1px solid linen"
  dashedRule: "1px dashed linen (price rows, legal bar)"
  nav: "1px bottom hairline, sticky, bone at 92% + blur"

motifs:
  perforation: "dotted line pattern: radial-gradient dots, 9x14px tiles, oxblood at 50% — section dividers (perf::after) and the lot card's left tag edge (larger 12x22px dots on linen)"
  globe: "wireframe SVG ellipse globe, linen strokes, ember pins; hover on the origin list scales its pin 1.6x"

motion:
  heroEnter: "3 elements, 0.7s ease, stagger 0.08/0.18/0.28s, translateY(14px)→0"
  scrollReveal: "lots rows, opacity only, 250ms, IntersectionObserver at .15"
  lotDetail: "max-height 0→80px, 200ms on hover"
  hoverLift: "linked rows/cards translateY(-2px) + photo scale 1.02-1.04 inside frame + shadow"
  buttons: "hover step -1.5px, press scale .97; primary casts shadow from #C84A1F at 55% on hover"
  underlines: "nav links draw 0→100% width, 200ms"
  reducedMotion: "all entrances/gains disabled via prefers-reduced-motion"

components:
  nav: "wordmark Fraunces 22 with oxblood period; mono-free links; cart pill 1px ink border"
  lotCard: "paper card, photo header 190px, perforated tag strip on left, key-value dl mono/plain, dashed price rule, ember CTA"
  bandStrip: "3 photos 300px height, 8px gap, radius 10, zoom on hover"
  principleRow: "mono number in oxblood, hairline top border, Fraunces h3 22px"
  lotRow: "150px photo thumb | mono lot number | name + hover-expand detail | mono spec in verdigris | mono price"
  tierRow: "name+freq | description | mono price, hairline-separated paper rows"
  stepCard: "Fraunces numeral at 25% opacity, h3, short body"
  press: "linen band, italic Fraunces quote max 26em"
  footer: "4 columns, mono headers in oxblood, dashed legal bar"

voice:
  - "Green-buyer register: farm names, altitudes, process times, bag counts."
  - "State the model directly; no 'not a blend' framing."
  - "Numbers in mono, units compact (2,050 m, 24-48 h)."

images:
  source: "real photography only; one distinct view per slot"
  treatment: "straight crop, no filters, no overlays; aspect fixed by slot"
