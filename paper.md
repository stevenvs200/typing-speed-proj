# Lockdowns at 200 WPM: How Global Events Shaped an Online Typing Craze

> **Course:** Programming for Data Science  
> **Author:** <your name>

---

### Abstract  
Online typing races might look like mindless fun, but the data they leave behind tell a bigger story. We pulled 159 monthly snapshots (July 2008 to September 2021) from *TypeRacer* and spotted three take-aways: (1) monthly races exploded 17× over the site’s life, (2) COVID lockdowns juiced those numbers even more, and (3) the fastest scores flatten out around 350–560 WPM. Outside events, social hype, and plain human limits all collide in this simple game.

---

## 1  Why This Matters  
Typing drills were once homework. *TypeRacer* flipped the script by making speed public—and competitive. Each race logs two gems: **how many races happened** and **the top WPM**. That’s a 13-year, crowd-sourced lab on habit and skill. Our big questions: *How did the pandemic shake things up, and can people still get faster?*

---

## 2  What We Did  
* **Data:** One CSV on GitHub—no scraping needed.  
* **Cleanup:** Drop commas, convert to numbers, parse months.  
* **Toolkit:** Conda env `typing-speed` (Python 3.10, pandas 2, matplotlib).  
* **Metrics:** Total races per month (traffic) + fastest WPM (skill cap).  
* **Test:** Welch t-test on pre-COVID vs COVID months.

Running  
`jupyter nbconvert --execute analysis.ipynb`  
recreates every figure under `outputs/`.

---

## 3  What We Found  
* **Growth curve:** Until 2017 the site grew almost exponentially, then stalled—until lockdowns blasted usage past 3.9 million races (Feb 2021).  
* **Lockdown bump:** Average races jumped 281 % and the stats back it up (*p* < 0.001).  
* **Speed limit:** Fastest human runs crawled to about 560 WPM, then flat-lined—biology and anti-cheat say that’s the ceiling.  
* **Oddballs:** Four months report >1 000 WPM. Same user, later banned. Proof that sanity checks matter.

---

## 4  So What?  
Lockdowns pushed folks toward quick, low-brain-power games. *TypeRacer* nailed that vibe, so its traffic spiked harder than Netflix. On speed, we’re hitting real finger-physics limits—unless someone invents a new keyboard layout or boots up bots.  

Yeah, the data are a bit coarse and one header’s misspelled, but everything’s public and easy to audit. A handful of pandas lines turns that CSV into a full-blown story.

---

## 5  Takeaway  
A tiny typing game mirrors global events and human ceilings. Usage grows, stalls, then spikes when life goes sideways; speed records creep up until muscles, hardware, or rule books say “stop.” Best part: one CSV and one notebook let anyone—especially us students—recreate the whole thing.

![Fig 1 Total races](outputs/figs/total_races_over_time.png)  
![Fig 2 Fastest WPM](outputs/figs/fastest_race_over_time.png)
