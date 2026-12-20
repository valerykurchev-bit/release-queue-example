# Release queue example

An example dashboard for a mobile team: which Android and iOS tickets are merged but not yet released, how long they have waited, a 30-day queue-size trend, and which tickets can move to Done.

**Everything in it is made up.** The tickets, people, features and numbers are sample data generated in the page itself. It does not connect to Jira, GitHub or anything else.

It is a single file, `index.html`. Open it in a browser, or serve it with any static host.

What it shows:

- Counters for tickets waiting, by platform, over a week old, already in a release, and blocked by a backend ticket.
- A release card per platform: the latest released version, the one in preparation, the latest release cut, and how many tickets have no fix version.
- A chart of when tickets became ready, a per-developer or per-feature breakdown, and a queue-size trend with release markers.
- A sortable, searchable ticket table with filters for release state, copy buttons for follow-ups and release notes, and filter links such as `#ios-done`.

## See also

- [Tallinn Flights 2026](https://valerykurchev-bit.github.io/tallinn-flights/): another single-page dashboard, on Tallinn Airport passengers, routes, airlines and fares in 2026, in English, Russian and Estonian. Unlike this example it uses real published figures. Source: [tallinn-flights](https://github.com/valerykurchev-bit/tallinn-flights).

## License

MIT, see [LICENSE](LICENSE).
