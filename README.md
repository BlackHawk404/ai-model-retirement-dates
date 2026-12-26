# AI model retirement dates

Announced shutdown dates for Claude, OpenAI, Gemini API and GitHub Copilot models, one row per model, with the replacement each vendor names, the model IDs and a link to the vendor's own page.

The data is the open copy of the [SyntaxRadar AI model retirement calendar](https://syntaxradar.com/ai-model-retirements). It is refreshed from that page every day. Last checked by SyntaxRadar: 2026-12-21.

## Files

| File | Use |
|---|---|
| [`data.json`](data.json) | Full data with vendor sources, for tools and scripts |
| [`data.csv`](data.csv) | The same rows for spreadsheets |
| [`calendar.ics`](calendar.ics) | One all-day event per shutdown date. Subscribe to the raw URL in Google Calendar, Outlook or Apple Calendar |

Raw URL for the calendar: `https://raw.githubusercontent.com/BlackHawk404/ai-model-retirement-dates/main/calendar.ics`

## Fields

`vendor`, `model`, `shutdown_date` (YYYY-MM-DD, the vendor's stated date), `replacement`, `model_ids`, `note`, `vendor_source` (the vendor's own page), `kind` (model or feature).

## Accuracy

Dates are copied as written from each vendor's deprecation page. Partner clouds such as Amazon Bedrock and Google Cloud can set later dates for the same model, so check your provider's page too. If a date looks wrong, open an issue or email work@syntaxradar.com.

## Licence

CC BY 4.0. Free to use, including commercially. Please credit it with a link:

> Source: SyntaxRadar AI model retirement calendar, https://syntaxradar.com/ai-model-retirements
