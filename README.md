# qawon

Clock page CLK2612221030A, published 2026-12-22 10:30 UTC.

qawon reads a timesheet exported as CSV and checks whether each logged shift was rounded the way your payroll policy says it should be. Small teams often round punches to the nearest tenth or quarter hour, and mistakes slip in when a shift that should round up gets rounded down, or the other way around. qawon flags those rows, shows the value it expected, and adds up the total drift so you can fix the sheet before the pay run goes out.

It ships as one Python 3 file with no dependencies. Save it anywhere on your path, mark it executable, and you are done. It needs Python 3.8 or newer and uses only the standard library.

Input

The CSV needs these columns: employee, date, start, end, and recorded_hours. Any other columns are ignored, so a full export from most time-tracking apps works without edits. Times must be 24-hour, such as 08:04 or 17:30.

Usage

Run it against a file:

    $ qawon timesheet.csv
    checked 412 shifts, 19 need attention
    row  employee   date        start  end    recorded  expected  delta
    37   R. Okafor  2026-11-02  08:04  16:31  8.45      8.50      +0.05
    88   L. Brandt  2026-11-03  09:00  17:19  8.30      8.25      -0.05
    ...
    net adjustment across flagged rows: +0.40 hours

Round to a quarter hour instead of the default tenth:

    $ qawon --step 0.25 timesheet.csv

Check a single person:

    $ qawon --employee "L. Brandt" timesheet.csv

Save only the mismatched rows for a manager to review:

    $ qawon --only-flagged -o review.csv timesheet.csv
    wrote 19 rows to review.csv

Use it in a script, where only the exit code matters:

    $ qawon --quiet timesheet.csv; echo $?
    0

Rounding modes deserve a closer look. nearest sends a punch to the closest step, so 8.46 hours becomes 8.5 at a tenth-hour step. up always rounds toward the end of the shift, which some employers use for paid overtime, while down is common in older policies and favours the business. Pick the mode that matches your written policy, because qawon only reports what disagrees with it.

Options

    --step H          rounding increment in hours (default 0.1)
    --mode MODE       nearest, up or down (default nearest)
    --employee NAME   only check rows for this name
    --only-flagged    print only rows with a mismatch
    -o FILE           write results as CSV instead of a table
    --quiet           print nothing and rely on the exit code

Exit codes

0 means every shift matches the policy. 1 means at least one shift was flagged. 2 means the file could not be read or a required column is missing.

Limitations

qawon trusts the start and end times it is given. Shifts that cross midnight are not supported yet and are reported with exit code 2 and a message naming the row. It does not know about breaks, so if your policy deducts a fixed unpaid break, subtract it in the export first. Overtime rules are out of scope; it only checks rounding.

FAQ

Does it modify my file? No. The input is read only, and output goes to standard output or to the path given with -o.

Why is a row flagged for a difference of three minutes? Any mismatch from the expected value counts, because payroll rules are usually exact. Adjust --step or --mode to match your policy, or accept the flags and ignore them.

Can it read semicolon-separated files? Not yet. Export with commas as the separator and periods as the decimal point.
