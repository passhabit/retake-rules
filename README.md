# <img src="img/source.svg" width="40" alt=""> Licensing Exam Retake Rules

You didn't pass. How soon can you try again, and how many tries do you get?

The answer depends on the license and the state, and it's usually buried deep in a candidate handbook. A nursing graduate waits 45 days. In Georgia, someone selling insurance waits 14, then 60 after a third miss. In Texas, the same person can book again after one day, as many times as they need.

This table puts those rules side by side: **43 licensing exams in 21 states and nationwide**, each with the official page it came from. We read every one in December 2026.

![Bar chart of the days you wait after one miss: 45 for the NCLEX, 30 for phlebotomy and the Ohio notary exam, 15 for EMT, 14 for the FAA drone exam and Georgia insurance, 2 for Maryland real estate and 1 for Texas insurance](img/waits.png)

## <img src="img/target.svg" width="26" alt=""> What Stands Out

- **Most state exams let you back within two days.** Of the 25 state rules here that give a wait, 23 are two days or less.
- **The limit matters more than the wait.** Arizona insurance gives you four tries in 12 months, then a full year off. Texas real estate gives you three, then 30 more class hours for each part you failed.
- **Some states never cut you off.** Ohio, Pennsylvania, Texas and Washington set no limit on insurance exams.
- **The clock on your course can run out first.** Ohio's insurance course certificate lasts 180 days. In Maryland, you have a year from finishing your real estate class to pass both parts.
- **You may only owe half.** Several states that split the real estate exam let you retake just the part you failed.

## <img src="img/table.svg" width="26" alt=""> Rules for Every Exam

| Exam | State | Days Before the Next Try | Tries Allowed | What Happens at the Limit |
|---|---|---:|---|---|
| Drone pilot (FAA Part 107) | National | 14 |  |  |
| EMT certification exam | National | 15 | 6 | Remedial training after three misses, then the full course again after six |
| ServSafe Manager | National | 0 | 4 in 12 months | 60 days after a second miss |
| Life and Health, Property and Casualty insurance | Arizona |  | 4 in 12 months | Wait a year |
| Life and Health, Property and Casualty insurance | California |  | 10 in 12 months | Barred from that exam for 12 months |
| Life and Health, Property and Casualty insurance | Florida |  | 5 in 12 months |  |
| Life and Health, Property and Casualty insurance | Georgia | 14 |  | 60 days after the third miss and each one after |
| Life and Health, Property and Casualty insurance | Illinois | 1 |  |  |
| Life and Health, Property and Casualty insurance | Indiana | 2 |  |  |
| Life and Health, Property and Casualty insurance | Michigan | 2 |  |  |
| Life and Health insurance | Minnesota | 2 |  |  |
| Life and Health, Property and Casualty insurance | Missouri | 1 |  |  |
| Life and Health, Property and Casualty insurance | Nevada | 1 |  |  |
| Life and Health, Property and Casualty insurance | New Jersey | 2 |  |  |
| Life and Health, Property and Casualty insurance | New York | 2 |  |  |
| Life and Health, Property and Casualty insurance | North Carolina | 1 |  | New application if you have not passed in six months |
| Life and Health, Property and Casualty insurance | Ohio | 2 | No limit | Course again if you have not passed in 180 days |
| Life and Health, Property and Casualty insurance | Pennsylvania | 2 | No limit |  |
| Life and Health, Property and Casualty insurance | South Carolina | 1 | 6 in a year |  |
| Life and Health, Property and Casualty insurance | Texas | 1 | No limit |  |
| Life and Health, Property and Casualty insurance | Virginia | 1 |  | 30 days after the third miss, for residents |
| Life and Health, Property and Casualty insurance | Washington | 2 | No limit |  |
| Notary public | California |  | 1 in a calendar month |  |
| Notary public | Ohio | 30 | 2 | New application and course fee after a second miss |
| NCLEX-RN and NCLEX-PN | National | 45 | 8 in a year | Some state boards set stricter limits |
| Nurse aide (CNA) | National |  | At least 3 | Each state sets its own limit above three |
| Phlebotomy technician (NHA CPT) | National | 30 |  | One year between tries after the third miss |
| Pharmacy technician (PTCE) | National | 0 |  | Six months before a fourth try, then proof of more study |
| Real estate entry license | Arizona | 1 |  | Pass within a year before you apply |
| Real estate entry license | California |  | No limit for 2 years | New application after two years |
| Real estate entry license | Georgia | 1 |  |  |
| Real estate entry license | Illinois |  | 4 | The course and the whole exam again |
| Real estate entry license | Maryland | 2 |  | The course again if both parts are not passed in a year |
| Real estate entry license | Massachusetts | 1 |  | Pass within two years of finishing the course |
| Real estate entry license | Michigan | 0 | No limit |  |
| Real estate entry license | Nevada |  |  | The whole exam again if both parts are not passed in 12 months |
| Real estate entry license | New Jersey | 2 |  | Pass and apply within one year |
| Real estate entry license | North Carolina |  | No limit | Pass both parts in the same 180 days |
| Real estate entry license | Ohio |  |  | New application after 12 months |
| Real estate entry license | Pennsylvania |  | No limit |  |
| Real estate entry license | Texas | 1 | 3 | 30 more class hours for each failed part |
| Real estate entry license | Virginia | 1 |  | Apply within a year of the first test |
| Real estate entry license | Washington |  |  | Both parts again if not passed within six months |

A blank means the source doesn't say. We don't fill those in with a guess.

## <img src="img/files.svg" width="26" alt=""> What's in the File

[retake_rules.csv](retake_rules.csv) has one row for each rule.

| Column | Meaning |
|---|---|
| `exam`, `state`, `field` | Which test it is. "National" means the rule is the same everywhere |
| `days_before_next_try` | The fewest days between a miss and the next try. A 24-hour wait before booking counts as 1 |
| `tries_allowed` | How many tries, and over what period |
| `at_the_limit` | What you face after too many misses, or when time runs out |
| `rule` | The rule in plain words |
| `source`, `source_url` | The handbook, law or agency page it came from |
| `checked` | When we last read it |


## <img src="img/limit.svg" width="26" alt=""> Know Before You Use It

- **Rules and fees change.** Check the source before you book or pay.
- **An open seat isn't promised.** The wait is the soonest the rules allow. The test center may be full.
- **It isn't every state.** These are the ones where we found a clear answer in an official source.
- **CDL and nurse aide limits vary by state.** The nurse aide row is only the federal minimum, and CDL isn't in the table.
- **This isn't legal advice.** Your result letter and your state's agency have the final word.

## <img src="img/flag.svg" width="26" alt=""> Credit and Corrections

The table is under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Use it in a class handout, a story or an app, and credit it like this:

> Retake rules: Pass Habit, December 2026, https://passhabit.com/second-try/

**See a mistake?** Open an issue with a link to the page that shows the right rule.

Kept by Pass Habit, practice for licensing exams. If you just missed one, [this page](https://passhabit.com/second-try/) turns your score report into a study plan, free.
