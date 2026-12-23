# Smart Frontdesk

[中文介绍](README.zh-CN.md) · [Visitor management](#choosing-the-right-appointment) · [Attendance dashboard](#reading-the-dashboard)

**If someone books two sessions and attends one, how many visitors should the front desk count?** The answer depends on the decision at hand. Staff need to see one person, two bookings and one arrival. Keeping those counts separate became a central design decision in this project.

I was the sole developer of this exhibition reception system during an internship. I used an AI coding assistant to draft code and troubleshoot integration issues. The screenshots show a subsequent portfolio redesign with **synthetic records**. This private case study contains only a project description and screenshots.

![Reception overview showing 34 arrivals out of 48 synthetic bookings and progress for three sessions](docs/overview.png)

*In this example, 14 appointments are still pending. The morning session is complete. The last session accounts for 11 of the 14 pending appointments.*

## Choosing the right appointment

The reception workflow starts with a web form or an Excel roster. Staff select an appointment, associate an NFC card with it and check the visitor in. A queue keeps spoken greetings from overlapping. The application selects greeting text using rules based on the visitor category.

![Visitor management screen showing appointment times, attendance, and masked demonstration card references](docs/admin.png)

The original import matched records by name and date. In a follow-up review, an AI coding assistant reproduced a failure in a temporary workbook. Importing a second session could erase a previous check-in. The revised design identifies each appointment separately and preserves the original check-in when a roster is imported again.

| Example | Morning session | Afternoon session |
| --- | --- | --- |
| Before the second import | Checked in | No booking yet |
| Original behavior after import | Record overwritten | Pending |
| Revised behavior after import | Check-in retained | Pending |

## Reading the dashboard

The dashboard groups appointments by scheduled date. The two lines show bookings and arrivals. The ring shows the distribution of visitor categories across bookings. A separate count estimates distinct visitors.

![Fourteen-day dashboard showing 450 synthetic appointments, 360 arrivals and 90 pending appointments](docs/dashboard.png)

*The 80% attendance rate is calculated from the 14-day example. It is not a measure of workplace performance.*

## Engineering and verification

- **Stack** — Python, FastAPI, Jinja2, pandas and Excel.
- **AI collaboration** — I used AI during implementation and debugging. In the portfolio revision, the assistant also helped reproduce the import error, revise the workflow and run regression tests.
- **Checks** — The follow-up version passed 12 automated tests, including re-import, recovery after restart and five concurrent check-ins in one process. Browser checks used simulated card reads.
- **Limits** — These checks do not establish performance with physical readers or multiple application processes. A useful next experiment would compare Excel and a transactional database under identical workloads, measuring lost updates and check-in latency.

The source code, workplace records, internal documents and conversation history are excluded. This repository contains no runnable application.
