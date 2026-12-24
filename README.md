<h1 align="center">Fritzson Louis</h1>
<p align="center"><strong>Identity and access management &nbsp; · &nbsp; Cloud security &nbsp; · &nbsp; Security operations</strong></p>
<p align="center">Healthcare IT &nbsp; | &nbsp; M.S. in Cybersecurity and Privacy, University of Central Florida</p>

In healthcare IT, “I can’t get in” can mean two different things. Sometimes the sign-in fails. Sometimes the application opens and the person can’t do their job. I’m interested in what happens between those two steps and how we can tell when access has gone wrong.

## What should change when someone changes roles?

I built a local access review in Python and SQLite using fictional accounts. In one example, an analyst moves into an auditor role. Both roles can read reports, but only the analyst needs to read individual events. Checking permissions one by one shows exactly what should stay and what needs review.

The exercise also checks expired grants, duplicate assignments and failed report delivery. **16 automated tests** cover the review, role changes and retries.

## How I got here

I returned to Valencia College in 2022. Programming and databases taught me how to express a rule in code. Cloud computing made me think about where that rule belongs. At UCF, I studied how to use logs and identity verification research to check whether a control works for the people who depend on it.

## Three programming projects you can run

| Start here | Try this | What I learned |
| --- | --- | --- |
| [**Python · Validate the input**](https://github.com/fritzsonlouis/scenario-python) | Compare February 29 in 1900 and 2000. Then try a future birthdate. | A date can exist and still be wrong for the form. |
| [**C++ · Check the rule**](https://github.com/fritzsonlouis/cplusplus) | Count multiples of 3 and 5 from 1 to 15. | Adding the counts gives eight. Checking the overlap gives seven distinct values. |
| [**JavaScript · Explain the result**](https://github.com/fritzsonlouis/color-tool) | Lighten the sample background by 20% with white text. | An appealing color can make the label harder to read. A contrast measurement makes that visible. |

[Project revisions and test commands](https://github.com/fritzsonlouis/fritzsonlouis/blob/main/REVISIONS.md) &nbsp; · &nbsp; [All programming projects](https://github.com/fritzsonlouis/fritzsonlouis/blob/main/ARCHIVE.md)

## Next question

How can a reviewer record why access was retained or removed while preserving the original evidence?
