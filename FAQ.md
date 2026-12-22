## Does it book anything?

No. It reads bookings you already made and plans around them. Booking and price shopping are outside its scope.

## Does it work without Gmail?

Yes, with less: save your confirmation emails as JSON (`{subject, from, date, body}`) and run [`tw.py extract`](Commands#extract) on the file, or tell the agent the bookings.

## Why is a line marked unverified?

It came from text matching and nobody has checked it against the email yet. The agent clears the mark only for fields it read in the source email.

## Which rules does it know?

US airport rules, car seats, medicines abroad and a few entry permits. They are on [Travel rules](Travel-Rules) with the date each was read. The agent looks a rule up again when it is older than its limit.

## Will it give me a forecast for next month?

No. Beyond about a week out it says no forecast exists yet and points to weather.gov, and gives typical weather as typical.

## An email was misread

The parsers are tested on made-up fixtures only. Open an [issue](https://github.com/m4bwav/travelwright/issues) describing the layout (airline, which field went wrong). Never paste the email itself.
