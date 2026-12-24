# Project revisions

[Profile](https://github.com/fritzsonlouis) · [Programming archive](ARCHIVE.md)

## December 23, 2026 · First tested revisions

Each source link below opens the exact revision tested. The notes in each repository track subsequent changes. Run commands from the root of the corresponding repository.

| Source snapshot | First check | What to expect | Revision notes |
| --- | --- | --- | --- |
| [Python](https://github.com/fritzsonlouis/scenario-python/tree/9f01c9bc423f975c2210593eef23dbc8454f6c9e) | `python3 -m unittest -v` | Seven test groups. The drawing checks simulate the graphics library. | [Date and decision rules](https://github.com/fritzsonlouis/scenario-python/blob/main/CHANGELOG.md) |
| [C++](https://github.com/fritzsonlouis/cplusplus/tree/6882155d8952e9bc3b7de510d618d0ec43031a75) | `python3 check.py` | Five programs build and 1,109 cases pass. | [Range and console behavior](https://github.com/fritzsonlouis/cplusplus/blob/main/CHANGELOG.md) |
| [JavaScript](https://github.com/fritzsonlouis/color-tool/tree/444163e513fcfac5d93c65e053731c3a40c9a811) | `npm test` | Four calculation test groups. Run `python3 browser_check.py` separately with Playwright. | [Color and contrast](https://github.com/fritzsonlouis/color-tool/blob/main/CHANGELOG.md) |

## A short walkthrough

Imagine reviewing a report of access changes. These are independent exercises in three decisions a reviewer faces.

1. **Is the date meaningful?** Run `python3 chapter9Classes101.py 2024-02-29` and change the year to 2023. The same month and day can have different outcomes. A reporting window would be a separate rule.
2. **Do the groups overlap?** Run the C++ range counter with `15 1`. Treat each number as a fictional record ID. Two filters flag five and three records, but ID 15 appears in both. Counting the intersection prevents an inflated total.
3. **Can someone read the result?** Open the color tool. The sample label shows how the contrast changes when the background changes. Switch to black text and check the result again.

## Picking up a change

Run the current checks, capture one example of the behavior you want to change, and turn it into a test. After the change, record the result in the project’s changelog. Add a dated snapshot here when the working example or its setup changes.
