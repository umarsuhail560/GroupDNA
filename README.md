# GroupDNA · WhatsApp group chat analysis

**Umar Suhail · UNLOX Data Science · November 2026 · Minor Project 02**

[Read the two-page PDF](GroupDNA_Umar.pdf) · [View the executed notebook](GroupDNA_Umar_NoRollNumberProvided.ipynb) · [Open in Colab](https://colab.research.google.com/github/umarsuhail560/GroupDNA/blob/main/GroupDNA_Umar_NoRollNumberProvided.ipynb) · [Download the synthetic chat](hostel_bois.txt)

Who talks most, when does the group get busy, and how do writing habits differ? GroupDNA answers these questions using **3,174 messages from six participants** in the synthetic Hostel Bois 4ever chat, covering 1 April through 30 May 2024.

## Findings

The busiest day was **4 May**, with 76 messages. Across all 60 days, **18:00–19:00** was the busiest hour, with 248 messages. Rahul wrote 30% of the chat, while Aman sent almost four out of five messages between 23:00 and 04:59.

| Member | Messages | Report label | Evidence |
| --- | ---: | --- | --- |
| Rahul | 953 | The Spammer | Averaged 4.5 consecutive messages per turn |
| Priya | 718 | The Group Mom | 621 matches for caring expressions or reminders |
| Neha | 635 | The Drama Queen | 63.3% of texts used all caps or repeated exclamation marks |
| Aman | 490 | The Night Owl | 79.8% of messages arrived during night hours |
| Karan | 354 | The Storyteller | Averaged 57 words per text |
| Vikas | 24 | The Ghost | Silent on 73.3% of days, including an 11-day stretch |

The labels follow the assignment’s playful rules. They describe patterns in a fictional dataset and have no diagnostic meaning.

## How the eight features work

1. **Parse the export.** Read one line at a time. Split each delimiter once to preserve punctuation inside messages. Join continuation lines to the preceding text and reset after a system event.
2. **Count activity.** Skip four system events. Include 32 media placeholders and 15 deleted messages in activity totals. Exclude them from word and length calculations, leaving 3,127 texts.
3. **Find peaks.** Count dates and hours separately. The peak hour combines every day in the export.
4. **Build the heatmap.** Increment one cell per message in a 6 × 24 NumPy array. Each row uses its own peak as the scale, so shading compares hours within a person. Use the message totals to compare people.
5. **Count words.** Lowercase the text, strip punctuation and filter common words. Dictionary counts produce ten group favourites and five per member. “Guys” led with 318 occurrences, followed by “bhai” with 160.
6. **Measure response gaps and silence.** Sort timestamps and record the gap whenever the sender changes. Rahul had the lowest mean gap at 34.9 minutes. A sender change is only an estimate of a reply, and overnight breaks can raise the mean.
7. **Assign labels.** Apply the rules in notebook order. Each rule selects the highest qualifying score among unassigned people. Equal scores go to the alphabetically first name.
8. **Print the report.** Combine rankings, activity, words, response gaps, silence and labels into one console view.

## What this project teaches

- A line in an export can be part of a longer message. Keeping track of the previous record prevents system notices from becoming user text.
- The denominator changes the meaning of a result. Media activity matters for message volume but would distort average writing length.
- NumPy row sums provide an independent check against dictionary counts. All six rows matched, and the matrix summed to 3,174.

## Run it

Open the Colab link above, upload the supplied `hostel_bois.txt` into the session’s Files panel and choose **Runtime → Run all**. For local use, place both files together, install JupyterLab and NumPy with `python -m pip install jupyterlab numpy`, then run `python -m jupyterlab` and open the notebook.

The analysis uses Python strings, collections, file I/O, datetime and NumPy. It expects the supplied 24-hour export format `DD/MM/YY, HH:MM - Sender: message`. Keep private chat exports and their outputs off public repositories.

## Report preview

![GroupDNA activity heatmap and member rankings](groupdna_report.png)
