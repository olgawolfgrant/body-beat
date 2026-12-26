# Body Beat: notes

Read this first in every session, and update it after every change. This repository is public: keep personal
details (health, body measurements, goals, emails) out of it, including this file.

## What it is
A home-screen web app for iPhone: a rolling upper/lower body training split with a daily log, plan, stats, an
exercise guide and a welcome screen. It is a fork of the Arnold Split app's index.html, with its own name,
workouts and guide. Data stays on the phone (localStorage); when opened inside Claude as an artifact it is also
saved to the viewer's private Claude storage.

## Current version
Version 2 (sw.js cache body-beat-v2). Bump APP_VERSION in index.html and CACHE in sw.js on every release.

## Programme
- Week: rest Monday and Thursday; upper body Tue, Fri, Sun; lower body Wed, Sat.
- Upper: chest-supported rows, incline press, neutral-grip pulldowns, lateral raises, shoulder press, rear delts,
  arms, Pallof press, optional sprint finisher. No shrugs or upright rows.
- Lower: glute-led in the style of The LA Booty Builder: hip thrusts, pull-throughs, B-stance RDL, reverse lunges,
  kickbacks, abductions. No squats, leg press, heavy barbell deadlifts.
- Every day has a warm-up and a cool-down with stretches.
- Guide: tap an exercise for stick-figure drawings (FORM table, drawn in code), tips and a YouTube search link.

## Changes from Arnold
- Name and greeting; Legs became Lower Body; new guide and first lifts for the top set.
- Removed: medication tracking, a private coach link, a Supabase address, launch-screen images.
- Goals start blank and are set under Setup.
- Supabase sync and Apple Watch feeds kept, optional and off until set up.

## To do
- Launch-screen images in the Body Beat style.
