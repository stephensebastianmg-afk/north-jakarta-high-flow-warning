# RiverWatch Jakarta

A small AI tool that predicts, one day ahead, whether the river near North Jakarta will carry unusually high flow.

## Inspiration

It is no secret that flooding is a part of life in North Jakarta. As a Filipino student studying in North Jakarta, whether it be the heart of Manila or the coast of Jakarta, floods are impossible to escape. With the city being low-lying and having rivers run through it, every rainy season becomes a worry for floods. What bothered me is that the warning often seems to come late, way too late. So I decided to change that, or at least attempt to!

I decided to make a small AI tool which uses free public data to give flood-response teams a heads-up the day before, so they'd have enough time to clear drains and anti-flood systems, while also warning people. Personally, I wanted to see how far this student project could get using my skills along with public data, no special sensors or anything fancy.

## What it does

The tool predicts, a day ahead, whether the river near North Jakarta will carry unusually high flow. Its main users would be neighborhood flood-response teams. These teams can check it daily and see if it says "High-flow likely tomorrow". On those occasions they can start preparing: clearing up drains, getting equipment ready, and warning residents and visitors. It's an early-warning system, not a replacement for official flood alerts. It acts as a vital supplementary tool.

**Inputs:**
- Rainfall today
- Rainfall over the last 3 days
- Rainfall over the last 7 days
- Today's river flow

**Output:** a yes or no to the question "Is tomorrow likely to be a high river-flow day?"

We counted a day as "high-flow" if the river's modelled flow was in the top 5% of the training years (above 16.3 m³/s).

For convenience, there is also a small web app that automatically takes the data live and shows the warning.

## How it works

RiverWatch was made in a Python notebook in Google Colab. It pulls in daily rainfall and modelled river flow from the Open-Meteo Weather API and Flood API. It takes the four inputs above, and a logistic regression turns them into a risk score. A 0.60 cutoff turns that score into a yes/no warning.

We trained on 2000-2020 data and tested on 2021-2024 data, ensuring no data leakage. We compared it with a simple baseline, "Tomorrow will be like today", to test its performance, and checked it against real flood records from Jakarta Open Data.

## How well it works

In the test years, there were 75 high-flow days. The model caught 48 and gave 172 false alarms. The model caught 78% more high-flow days than the baseline, with the drawback of more false alarms.

Those 75 high-flow days were part of 42 separate high-flow events. The model warned ahead on the first day of 15 of those events, while the baseline caught none.

For real 2020 floods in Jakarta Utara (North Jakarta), it warned for 16 of the 30 flood dates. In real life, the start of a high-flow event is the most vital time for a warning, which makes this the most crucial result.

## Challenges

- There was unfortunately no free daily record or database for street flooding, whether from private sources or official government bodies. This was a big setback.
- The flood records were messy, with consistent typos and inconsistent dates, and only 2020 had day-level data. It would be great if in the future the government could provide accurate and reliable data.
- The official Jakarta data portals were often slow or down, which made it hard to download and re-check the flood records.

## Limitations and what's next

- The tool predicts high river flow, **not** street flooding.
- I had no drainage or tide data.
- The 2023-2024 records were monthly only, and I wasn't able to find any data to test day-level warnings there.

Realistically, the next steps would be adding tide and drainage data and, if possible, using hourly rain, adding local river gauge readings, and testing it with a real flood-response team to get their feedback.
