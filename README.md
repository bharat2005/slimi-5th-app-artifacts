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
