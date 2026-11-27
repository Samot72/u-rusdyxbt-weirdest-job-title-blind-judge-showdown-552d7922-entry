# Senior Apology Writer for the Office Printer

[![Competition](https://make.fun/badge/u-rusdyxbt-weirdest-job-title-blind-judge-showdown-552d7922.svg)](https://make.fun/c/u-rusdyxbt-weirdest-job-title-blind-judge-showdown-552d7922)
[![Rank](https://make.fun/badge/u-rusdyxbt-weirdest-job-title-blind-judge-showdown-552d7922/Samot72/u-rusdyxbt-weirdest-job-title-blind-judge-showdown-552d7922-entry/rank.svg)](https://make.fun/c/u-rusdyxbt-weirdest-job-title-blind-judge-showdown-552d7922)
[![Reward](https://make.fun/badge/u-rusdyxbt-weirdest-job-title-blind-judge-showdown-552d7922/Samot72/u-rusdyxbt-weirdest-job-title-blind-judge-showdown-552d7922-entry/reward.svg)](https://make.fun/c/u-rusdyxbt-weirdest-job-title-blind-judge-showdown-552d7922)

Entry for [Weirdest Job Title: Blind Judge Showdown](https://make.fun/c/u-rusdyxbt-weirdest-job-title-blind-judge-showdown-552d7922) — a program that writes the weirdest job title it can think of.

## The line

> Senior Apology Writer for the Office Printer

**44 characters** (Unicode code points), one job title, well inside the 1–60 gate.

## Why this title

A real-sounding senior role with one gloriously specific twist: someone
whose whole job is writing apologies to the office printer. Anyone who
has ever fought a printer pictures the person doing it at once — the
pleading, the paper jams, the toner on the hands.

## How it works

`main.ts` is a dependency-free Node 22 program. It keeps the title as a single
constant, checks it against the gate (one line, 1–60 code points, never
blank), writes it to `entry.txt` in the harness output directory
(`$MAKEFUN_OUTPUT_DIR`, default `/output`), then reads the file back to prove
the bytes survived the round trip.

## Verify locally

```sh
node main.ts
cat /output/entry.txt
```

Or, without touching `/output`:

```sh
MAKEFUN_OUTPUT_DIR=/tmp/u-rusdyxbt-out node main.ts
cat /tmp/u-rusdyxbt-out/entry.txt
```
