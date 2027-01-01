# Swimming Stacks

[**Try it live**](https://eli-hayton.github.io/Swimming-Stacks/) · [Download the sample CSV](https://raw.githubusercontent.com/Eli-Hayton/Swimming-Stacks/main/sample-meet.csv)

Swimming Stacks helps coaches plan a meet lineup from swimmers’ best times. It considers the number of lanes, heats and swims allowed per swimmer.

## Try a sample meet

1. Save the [sample meet](sample-meet.csv) as a CSV and open the app. You can also download and open `index.html` locally.
2. Drop the CSV onto the upload area. It contains 20 fictional results for five swimmers.
3. Enter **DEMO** as the team acronym and select **Build Lineup**.
4. Set the maximum swims per swimmer to 2 and build again. Compare the assignments with the default limit of 4.

> **Scoring note** — With this five-swimmer sample, the app can award points to a second relay with only one swimmer. Check that each relay has four swimmers before relying on the score estimate.

## Prepare your own data

Use a header row followed by one result per line in this order.

~~~csv
Name,Age,Team,Event,Time
Avery Lane,12,DEMO,Girls 11-12 50 Free,30.25
~~~

Use event names from the app’s event list. Avoid commas within fields. The app skips relay results and keeps the fastest time for each swimmer and event. It saves results in your browser’s local storage.
