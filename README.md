# YouTube Trending Videos: Data Wrangling with pandas

Analysis of **trending YouTube videos in 10 countries** (Canada, France, Germany, UK, India, Japan,
South Korea, Mexico, Russia, USA): 15 data-wrangling questions answered with pandas.

> MSc Data Science, University of Milano-Bicocca, *Foundations of Computer Science* course.
> Team project by **Beatrice Bigoni**, Davide Cavallo and Giacomo Villani.

## What is inside

- Concatenation of 10 country files into one dataframe with a `country` column
- Handling of cumulative view counts (keep the last trending day per video before summing per channel)
- Filtering of videos with disabled comments or ratings, or removed videos
- Like/dislike ratio with a safe division
- Grouping publish times into 10-minute slots and computing statistics per slot
- Splitting and exploding the multi-valued `tags` field, statistics per tag and per (tag, country)
- Joining the JSON category files and counting videos with unassignable categories

## Run it

```bash
pip install -r requirements.txt
jupyter notebook youtube_trending_analysis.ipynb
```

Download [Trending YouTube Video Statistics](https://www.kaggle.com/datasets/datasnaek/youtube-new)
and unzip the CSV and JSON files into `data/`.

## Skills shown

Python · pandas · data cleaning · groupby / aggregation · string and datetime handling · JSON
