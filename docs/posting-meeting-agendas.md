# Posting a meeting agenda

Bylaws: the President circulates a draft agenda to the board, then posts the final one on the website and social media at least a week before the meeting. Al emails the board a draft, then sends Steve a separate "green light to post" email with the final .docx attached. Post only the version from the green-light email, because earlier drafts often get corrected.

## Steps

1. **Get the final agenda.** Find Al's green-light email and save the attached .docx to `~/Downloads`. Its file name looks like `2026-121426 Monthly Meeting agenda.docx`.
2. **Convert it to PDF with LibreOffice.** Don't use Pages or Chrome.
   ```bash
   soffice --headless --convert-to pdf --outdir <scratch dir> "~/Downloads/<agenda>.docx"
   ```
   Check the text with `pdftotext`, and remove any trailing blank pages.
3. **Save the PDF** as `public/documents/agendas/YYYY-MM-DD-<general|board>-meeting-agenda.pdf`.
4. **Update the event** in `src/content/events/YYYY-MM-DD-<...>-meeting.md`. Create the event if it doesn't exist; a one-off event overrides the recurring meeting for that date.
   - Add the attachment:
     ```yaml
     attachments:
       - label: "Agenda"
         file: "/documents/agendas/YYYY-MM-DD-...-agenda.pdf"
     ```
   - Write a summary and body from the agenda. Start with the headline item (a speaker, a vote, a bylaws change), then a short "Also on the agenda:" list, written in plain language. Leave out routine items such as roll call, minutes approval and the treasurer's report.
   - Keep the closing line about meeting in person and on Zoom.
5. **Check it.** Run `npm run build` and look at the event page in the dev server. Click the Agenda link.
6. **Commit to `main`** with a message like "Post December 14 general meeting agenda", then push. GitHub Actions deploys it.
7. **Tell Al it's live**, with a link to the event page.

## Watch for

- Typos in dates in Al's document, such as a wrong year for the next meeting. Post the PDF as Al wrote it and point out the typo to him; don't edit his file.
- If the event page was written earlier from Al's summary email, update its agenda list to match the final agenda.
