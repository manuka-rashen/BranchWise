# BranchWise · Cash Counter Academy

[**Launch the live demo**](https://manuka-rashen.github.io/BranchWise/) · [**Read the training manual**](https://manuka-rashen.github.io/BranchWise/#manual)

BranchWise is a browser-based learning management system and teller simulator by **Manuka Rashen**. Learners practise handling cash, checking documents and making decisions at a fictional Sri Lankan bank. Instructors can review errors and assign follow-up lessons.

[![First-person cash deposit exercise with a signed slip, training notes, printer, teller terminal and counting machine](docs/counter.svg)](https://manuka-rashen.github.io/BranchWise/)

## Try a cash deposit

Choose **Launch simulator → Cash deposit → Practise**. No account or real banking details are needed.

1. **Inspect the slip.** Check the customer’s name, account and signature. Make sure the amount in words matches the figures.
2. **Count the cash.** Drag the bundle to the counter or select **Note counter**. Check the denominations and enter the total.
3. **Post the credit.** Use the demo login in TellerPro, select **Cash deposit** and check the account and amount before posting.
4. **Print and hand over.** Feed the original slip into the printer. Check the printed credit, file the original and return the validated carbon copy.

The 12 scenarios also cover withdrawals, missing passbooks, signature mismatches, officer approvals, passbook updates, utility and card payments, transfers, account closure and till balancing.

## Learn and track progress

[![Learner dashboard showing the Cash Counter Academy course, learning path and progress by activity](docs/dashboard.svg)](https://manuka-rashen.github.io/BranchWise/)

Learners can take a starting quiz, work through seven short lessons, watch a captioned walkthrough and practise before attempting a timed assessment. Each assessment allows three minutes of decision time. Automatic movements pause the clock. Critical errors can end an attempt early.

To earn the printable demo certificate, complete all seven lessons, score at least 80% on the knowledge assessment and pass both timed deposit and withdrawal assessments. Practice runs appear in the learner’s history and do not count towards certification.

## Read the field guide

[![Funds transfer guide with numbered steps and a worked debit and credit example on facing pages](docs/manual.svg)](https://manuka-rashen.github.io/BranchWise/#manual)

The [interactive manual](https://manuka-rashen.github.io/BranchWise/#manual) contains nine searchable guides. Turn pages by swiping, selecting a corner or pressing the arrow keys. Adjust the text size, switch to focus mode or jump straight into a related exercise. Download one guide or the complete 10-page PDF from the reader.

## Explore the other workspaces

Use the profile menu to switch roles.

| Workspace | What to try |
| --- | --- |
| Instructor | Add a quiz question, publish a lesson, review course versions and identify skills learners need to revisit. |
| Administrator | Enrol a fictional learner, preview a sample HR CSV, configure the approval threshold and export reports. |

## Run locally

Download [index.html](./index.html) and open it in a modern browser. The code, fonts, artwork, PDFs and video are embedded. No build step, server or API keys are required.

- **Graphics** use WebGL with a software fallback. Animated hands and equipment appear against a fixed branch backdrop. The teller terminal opens in a separate panel for readability.
- **Accessibility** includes labelled alternatives to dragging, a sound toggle and support for the device’s reduced-motion setting.
- **Learning records** use browser storage. Reports support CSV and print-to-PDF, and xAPI statements can be exported locally. The demo does not send records to a learning record store.

## Demo scope and credits

Crestworth Bank, customer records and procedures are fictional. Use sample information only. This independent portfolio project simulates roles and officer decisions in a single browser. It does not enforce production access controls or process real transactions. The learning companion uses local keyword matching.

Designed and developed by Manuka Rashen with AI assistance. The fictional branch artwork was AI-generated. DM Sans and Caveat are distributed under the SIL Open Font License. Font and Lucide icon notices are included in the HTML.
