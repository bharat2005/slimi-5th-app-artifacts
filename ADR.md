# ADR 001: Subdomains decompositioin

Status: Accepted (2026-07-12)

## Context
decomposed all defiined user jouneys into subdomains for small scope to focus at a time. as subdomains, bounded context, moudles/services maps 1:1:1 in genral case, i would be able to fouces on only certain part at a time, wihout caring about other

## Decision
divied into 2 core, 1 sup, 3 gen subdomains, now i will desgin global erd for interdep moudle definatioins, along with deeepening each moudles edr before impl

## Consequences
+ focus on one part at a time, so dont feel overwhelmed
+ established pattern as per DDD
- not sure if its the best possible workflow, but will learn from mistakes if wrong.

-- 

# ADR 002: Implementation order

Status: Accepted (2026-07-12)

## Context
implenatoin to be impl either moudlue by moudle, or choose impl user joueny by user jouney

## Decision
impl uj by uj

## Consequences
+ working mini app
+ help asumption based cross moudle impl

# ADR 003: Start Desgining & Implementation (Sub-App)

Status: Accepted (2026-07-12)

## Context
fucking confused!!!!!!!!!! struggling with whole arch and designing all subdoamins at once, always been working with firebase, ui driven impl toy apps, zero idea about designing u[frnt fluff

## Decision
just consider core domains (one at a time) as mini-app and start desgining and imple it only, foget rest, might cause conflicts system wide later, refine later, now this is the only best productive aprch

## Consequences
+ more progress
+ less stuggle
- system wide issues
