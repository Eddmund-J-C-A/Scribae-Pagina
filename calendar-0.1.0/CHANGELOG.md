# Changelog — Calendar add-on

## v0.1.0 — first version
Your timeline laid out on the in-world calendar. Works with app **4.2.0** (no app update needed).

- **Year view:** the year as twelve months in two halves, with the holidays (Antaeri, the three Asaerdaegi days, Posaeri — and
  Itasaerdaegi in leap years) as bands between them. **Month view:** one month big, event titles inside their days.
  ◀ ▶ (or the arrow keys) step through years or months; click a month's name to open it; type a year to jump.
- **Holidays belong to no day of the week.** The week carries straight on across them (day 1 of Seritapi in year 0 is the first
  weekday). A holiday shows "outside the week", never a weekday. *Note:* the main app's own timeline wording still counts holidays
  inside the week; that gets the same rule in the next app update, so until then the two can name a different weekday for the same date.
- **Everything is placed where it belongs:** a day event on its day, a multi-day event on every day it covers, a holiday event on the
  holiday, a month-only date as "sometime in that month", and year-only dates or long reigns in a strip above the year.
- **Show:** events, plus optional **births** and **deaths** of the people in your timeline. A search box finds events in *any* year
  and jumps there. The side list shows what's in the year, the month, or the day you clicked. Eras are named in the year heading.
- **Add and change dates.** *+ Add event* creates an event; *Edit date…* changes the date of an event, a birth or a death (an event
  can be a single date or have an end date); *Move to another day…* then click a day, and a multi-day event keeps its length.
  The date form offers months, **each holiday as its own choice**, or "just the year", and refuses impossible dates (a day past 30,
  an end before its start, the leap-year holiday in an ordinary year). Every save re-reads the current timeline file and changes only
  that event or person, so edits made elsewhere in the meantime are kept. The main timeline shows the change the next time you open
  its Builder or restart the app.
- Built on a copy of the main app's own day-counting code, so a date lands on the same day as in the timeline (checked on thousands of dates).

### Not yet
- Other regions' calendars; editing an event's participants or description (use the main app's Builder); a "today" marker.
