Check Gmail for new interview invitations and update the Notion job hunting database.

## Instructions

**Step 1: Search Gmail for recent interview-related emails**
Use `mcp__claude_ai_Gmail__gmail_search_messages` with this query:
```
q: "newer_than:1d (interview OR phone screen OR recruiter OR scheduling OR 'wants to speak with you' OR 'would like to schedule' OR 'interview invitation' OR 'interview confirmation' OR 'schedule a call' OR 'hiring manager' OR 'technical interview' OR 'onsite' OR 'virtual interview' OR 'next step in your application' OR 'recruiter call' OR 'phone screen')"
maxResults: 20
```

If the user provides a custom time range argument (e.g., `3d`, `7d`, `2w`), replace `1d` with that value.

**Step 2: Read each matching email**
For each result, use `mcp__claude_ai_Gmail__gmail_read_message` to get the full content. Only process emails that are genuinely interview invitations, scheduling, or interview-related communications from recruiters — skip job board spam, newsletters, rejections, and marketing.

**Step 3: Fetch existing Notion database entries**
Query the 2026 Job Interview Status database to check for existing entries:
- Database ID: `2e27a84e-3b8e-80cf-842c-c395c1e5c1cb`
- Data source ID: `2e27a84e-3b8e-81d6-af5a-000ba338076d`
- View URL: `view://2e27a84e-3b8e-810e-b0ef-000c7ec869b7`

Use `mcp__claude_ai_Notion__notion-query-database-view` to get all current entries.

**Step 4: For each genuine interview email, decide: CREATE or UPDATE**
Compare company name AND job title against existing entries:
- If the SAME company + role already exists: UPDATE the existing record (Round, Updated date, append Interviewer name)
- If it's a NEW company or a DIFFERENT position at the same company: CREATE a new record

**Step 5: Create new records**
Use `mcp__claude_ai_Notion__notion-create-pages` with:
```
parent: {"data_source_id": "2e27a84e-3b8e-81d6-af5a-000ba338076d"}
```
Properties to set:
- `Company`: company name
- `Title`: job title/position
- `Round`: `["HR"]` (initial recruiter contact)
- `Status`: "On-Going"
- `date:HR Date:start`: date of the email (YYYY-MM-DD)
- `date:HR Date:is_datetime`: 0
- `date:Updated date:start`: today's date
- `date:Updated date:is_datetime`: 0
- `JD`: brief job description from the email
- `Recruiter`: the person who sent the initial invitation
- `Number`: next sequential number after the highest existing entry

**Step 6: Update existing records**
Use `mcp__claude_ai_Notion__notion-update-page` to update:
- `Round`: update to the new round (HR, 1st, 2nd, 3rd, Final, etc.)
- `date:Updated date:start`: today's date
- `Interviewer`: append the new interviewer name with round label (e.g., "Nick Brown (Final)"). If there are existing names, append with comma separator.
- NEVER overwrite `HR Date` or `Recruiter` on existing entries

**Step 7: Report**
Summarize what was found and what actions were taken. If no new interview invitations were found, say "No new interview invitations found."

## Database Schema Reference
```sql
Company (title), Title (text), Round (multi_select: HR/1st/2nd/3rd/4th/Final/Assessment/offer),
Status (select: On-Going/Rejected/Offer/Ghosted/Cancelled), HR Date (date), Updated date (date),
JD (text), Reason (text), Number (number), Recruiter (text), Interviewer (text)
```
