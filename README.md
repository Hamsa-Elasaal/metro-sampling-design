![Extended metro line for Cairo University students](metro-banner.jpg)

![Cairo Metro](metro-station.jpg)

Cairo Metro.

# Sampling Design: Extended Metro Line for Cairo University Students

Which students should be surveyed, and how, to study use of the extended metro line?

## Why this project

The team rides the metro to Cairo University every day, and the proposal for a new line to serve the campus came out of that daily commute. The question here started from it: whether a systematic sample of the student body is enough to support a study of how students travel and what an extended line would change for them.

## The question

How should a sample be designed to study use of the extended metro line among Cairo University students?

## The data

The sampling frame is the list of Cairo University students, with each student's ID as the sampling unit. The population is about 207,855 students. No dataset is included: the deliverable is the sampling design itself.

## The method

Systematic sampling. The sampling fraction is f = 0.2, so the interval is k = 5: a random start at position 4, then every fifth student from there (the 4th, 9th, 14th and so on). The sample size follows from the population and the interval: 207,855 / 5 = 41,571 students. Everyone in the frame has the same chance of selection, so the sample is self-weighted, and the design needs only one random number to start. The students drawn were then asked whether they use the metro, which fed into the main survey.

## Main finding

The design yields a sample of 41,571 students drawn systematically from a frame of about 207,855, with equal selection probability and no duplication: student IDs are unique, every ID belongs to an enrolled student, and each ID maps to one person. The one frame property it does not fully meet is coverage. Some students were absent during data collection, so the sample carries a risk of undercoverage, which a complementary sample or sample weights could correct. Systematic sampling is also expected to be more precise than simple random sampling as long as the order students arrive in has no periodic pattern; batch arrivals from class schedules are the risk to that. The report recommends stratified or multi-stage sampling for future work, to look at particular subgroups. The full written report, with the frame description, the sample size calculation and that recommendation, is in this repository as `metro-sampling-report.pdf` (5 pages).

## Tools used

The report does not name the software used for data entry.

## How to run / reproduce

No code is included; the design is a procedure. To repeat it: take the university's student list, set the sampling fraction to 0.2 (interval k = 5), draw a random start between 1 and 5 (the report used 4), and take every fifth student from there.

## Contents

- `README.md`: this file.
- `project-brief.pdf`: a one-page summary of the project.
- `metro-banner.jpg`: the banner above.
- `metro-station.jpg`: a Cairo Metro photo.
- `metro-sampling-report.pdf`: the full project report, 5 pages.

## Notes

- Every figure quoted above comes from the full report, included in this repository as `metro-sampling-report.pdf`.
- No student data is included: no student list, no IDs, no responses.
- The coverage gap is the design's stated limitation, reported here as the report states it.

---

Hamsa Hani Elassal · [github.com/Hamsa-Elasaal](https://github.com/Hamsa-Elasaal)
