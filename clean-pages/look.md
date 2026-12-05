# The look, in numbers

Start from these values and the CSS starter below. To use a brand's own colours, keep the roles: one soft tint for
alternate sections, one accent for actions, ink with a contrast of at least 7:1 on white and soft ink of at least
4.5:1, and white text on the accent at 4.5:1 or more.

## Colours

| Role | Default | For |
|---|---|---|
| tint | `#e2ebf5` | the first part, every other section, the footer |
| ink | `#18213b` | text |
| soft | `#46506c` | second lines and small print |
| accent | `#24438c` | buttons, links, big numbers, list dots, the focus ring |
| accent, pressed | `#1a3270` | a button under the pointer |
| rule | `#c9d5e6` | thin lines: under the bar on phones, between questions |

White for everything else. Light only.

## Type

- **Lexend,** weights 400 and 600 (700 only for big step numbers), `font-display: swap`, with a fallback sized to match
  it so nothing jumps when it loads. Preload the file.
- **Text:** 18 px, line height 1.5; 20 px on wide screens. Small print: 16 px. Nothing under 16 px.
- **H1:** 600, 36 px on phones (32 px on screens under 600 px tall), 54 px on computers (a homepage may go to 80 px),
  letter spacing about -0.03em, balanced.
- **The line under the H1:** 19 px on phones, 23 px on computers.
- **A section's heading:** 28 px on phones, 34 to 46 px on computers.
- **A section's one big number:** up to 76 px on phones, 120 to 150 px on computers. Step numbers: 62 and 112 px.

## Pieces

- **One breakpoint** for phones and computers: 760 px wide.
- **The bar:** 60 px tall on phones, 76 px on computers; a round photo of 40 and 48 px; the name 16 and 18 px, 600.
  On phones, a 1 px line in the rule colour under it.
- **Buttons:** 54 px tall, 14 px corners, a 2 px accent border, 600 at 18 px. The main one filled, the second an
  outline. Stacked at `min(100%, 330px)` on phones, side by side on computers. The bar's button is smaller (44 px).
- **Sections:** 84 px of space above and below on phones, 128 px on computers; 24 and 32 px at the sides; centred.
- **Steps:** the big number beside the step on phones, above it on computers, two to a row.
- **Questions:** `details` rows, a thin line between them and a small chevron; each row 60 px or more to tap.
- **Footer:** on the tint; the name 28 and 36 px; small print 16 px in soft; links 1.4em apart, padded to 44 px on phones.
- **A legal page:** the H1, one line and "In short" in the tint (points 20 and 23 px, with accent dots); then the full
  text on white, one column at most 640 px wide, 17 px on phones and 18 px on computers, line height 1.6.
- **Focus:** a 3 px accent outline, 4 px out.

## CSS starter

```css
@font-face{font-family:Lexend;src:url(/fonts/lexend.woff2) format("woff2");font-weight:400 700;font-display:swap}
@font-face{font-family:"Lexend fallback";src:local("Arial");size-adjust:108.7%;ascent-override:92%;descent-override:23%;line-gap-override:0%}
:root{--tint:#e2ebf5;--ink:#18213b;--soft:#46506c;--accent:#24438c;--pressed:#1a3270;--rule:#c9d5e6;--bar:60px}
*{box-sizing:border-box}
html{-webkit-text-size-adjust:100%;scroll-behavior:smooth;scroll-padding-top:var(--bar)}
body{margin:0;background:#fff;color:var(--ink);font:400 18px/1.5 Lexend,"Lexend fallback",Arial,sans-serif}
h1,h2,h3,p,ul,ol,figure{margin:0}
ul,ol{padding:0;list-style:none}
img{display:block;max-width:100%;height:auto}
a{color:var(--accent);text-underline-offset:.2em}
:focus-visible{outline:3px solid var(--accent);outline-offset:4px;border-radius:6px}
.bar{position:sticky;top:0;z-index:5;display:flex;align-items:center;justify-content:space-between;gap:12px;height:var(--bar);padding:0 16px;background:#fff;box-shadow:0 1px 0 var(--rule)}
.name{display:flex;align-items:center;gap:10px;color:var(--ink);font-size:16px;font-weight:600;text-decoration:none;white-space:nowrap}
.name img{width:40px;height:40px;border-radius:50%;object-fit:cover}
.bar .btn{display:none;width:auto;min-height:44px;padding:8px 18px;font-size:16px;border-radius:12px}
.bar.show .btn{display:inline-flex}
.first{padding:28px 24px 64px;background:var(--tint);text-align:center}
h1{max-width:11em;margin:0 auto;font-size:36px;font-weight:600;line-height:1.12;letter-spacing:-.025em;text-wrap:balance}
.lead{max-width:21em;margin:14px auto 0;font-size:19px;line-height:1.45;text-wrap:balance}
.do{display:flex;flex-direction:column;align-items:center;gap:12px;margin-top:24px}
.btn{display:inline-flex;align-items:center;justify-content:center;width:min(100%,330px);min-height:54px;padding:10px 30px;border:2px solid var(--accent);border-radius:14px;background:var(--accent);color:#fff;font:600 18px/1.2 Lexend,"Lexend fallback",Arial,sans-serif;text-align:center;text-decoration:none}
.btn:hover{background:var(--pressed);border-color:var(--pressed)}
.btn--line{background:none;color:var(--accent)}
.btn--line:hover{background:var(--accent);color:#fff}
.call{margin-top:16px;font-size:17px;color:var(--soft)}
.part{padding:84px 24px;text-align:center}
.part--tint{background:var(--tint)}
.part h2{max-width:19em;margin:0 auto;font-size:28px;font-weight:600;line-height:1.22;letter-spacing:-.015em;text-wrap:balance}
.part h2+p{max-width:24em;margin:12px auto 0;text-wrap:balance}
.big{display:block;margin-bottom:18px;font-size:min(76px,18.5vw);font-weight:600;line-height:1;color:var(--accent)}
.steps{display:grid;gap:34px;max-width:820px;margin:44px auto 0;text-align:left;counter-reset:step}
.steps li{display:grid;grid-template-columns:58px 1fr;column-gap:12px}
.steps li::before{counter-increment:step;content:counter(step);grid-row:span 2;font-size:62px;font-weight:700;line-height:.86;letter-spacing:-.04em;color:var(--accent)}
.steps b{font-size:21px;font-weight:600;line-height:1.25;text-wrap:balance}
.steps p{margin-top:6px;color:var(--soft)}
.qa{max-width:808px;margin:0 auto;padding:84px 24px}
.qa h2{margin-bottom:18px;font-size:32px;font-weight:600;line-height:1.2;text-wrap:balance}
details{border-bottom:1px solid var(--rule)}
summary{position:relative;padding:19px 40px 19px 0;font-weight:600;list-style:none;cursor:pointer}
summary::-webkit-details-marker{display:none}
summary::after{content:"";position:absolute;right:8px;top:24px;width:9px;height:9px;border:solid var(--accent);border-width:0 2.5px 2.5px 0;transform:rotate(45deg)}
details[open] summary::after{top:28px;transform:rotate(-135deg)}
details p{padding:0 40px 22px 0;color:var(--soft)}
footer{padding:72px 24px 84px;background:var(--tint);text-align:center}
footer .name{justify-content:center;font-size:28px}
.small{max-width:34em;margin:12px auto 0;font-size:16px;line-height:1.5;color:var(--soft);text-wrap:balance}
.small a{display:inline-block;padding:10px 6px;margin:-10px -6px}
.small a+a{margin-left:calc(1.4em - 6px)}
@media (min-width:760px){
  :root{--bar:76px}
  body{font-size:20px}
  .bar{padding:0 max(32px,calc(50vw - 640px));box-shadow:none}
  .name{gap:14px;font-size:18px}
  .name img{width:48px;height:48px}
  .first{padding:64px 32px 104px}
  h1{font-size:54px;line-height:1.06;letter-spacing:-.035em}
  .lead{margin-top:20px;font-size:23px}
  .do{flex-direction:row;justify-content:center}
  .btn{width:auto}
  .part{padding:128px 32px}
  .part h2{font-size:clamp(34px,3.2vw,46px);line-height:1.15;letter-spacing:-.025em}
  .part h2+p{margin-top:16px;font-size:22px}
  .big{margin-bottom:26px;font-size:clamp(120px,10.5vw,150px)}
  .steps{grid-template-columns:repeat(2,1fr);gap:56px 64px;margin-top:72px}
  .steps li{display:block}
  .steps li::before{display:block;margin-bottom:20px;font-size:112px}
  .qa{padding:128px 24px}
  .qa h2{margin-bottom:28px;font-size:46px}
  footer{padding:110px 32px}
  footer .name{font-size:36px}
}
@media (max-width:759.98px) and (max-height:599.98px){h1{font-size:32px}}
@media (prefers-reduced-motion:reduce){html{scroll-behavior:auto}}
```

Use `.part` and `.part--tint` in turn. Put `data-act` on every block of the page's own buttons, and on any form.

## The bar's button: shown only when nothing else is

```html
<script>
(function(){var bar=document.querySelector('.bar'),own=[].slice.call(document.querySelectorAll('[data-act]'));
if(!bar||!own.length)return;
function check(){var top=bar.offsetHeight,seen=own.some(function(e){var r=e.getBoundingClientRect();return r.bottom>top&&r.top<innerHeight});bar.classList.toggle('show',!seen)}
addEventListener('scroll',check,{passive:true});addEventListener('resize',check);check()})();
</script>
```

## A legal page's first part

```css
.short{max-width:620px;margin:52px auto 0;text-align:left}
.short h2{font-size:28px;font-weight:600;line-height:1.22;text-align:center}
.plain{display:grid;gap:22px;margin-top:28px;font-size:20px;line-height:1.45}
.plain li{position:relative;padding-left:30px}
.plain li::before{content:"";position:absolute;left:3px;top:.5em;width:10px;height:10px;border-radius:50%;background:var(--accent)}
.full{max-width:640px;margin:0 auto;padding:72px 24px 88px;font-size:17px;line-height:1.6}
@media (min-width:760px){.short{max-width:700px;margin-top:72px}.short h2{font-size:36px}.plain{gap:24px;font-size:23px}.full{font-size:18px}}
```
