Constructs a list of trip reports, calculates and assigns each it's 'academic year' based on its date.

For every article of `Type`: `trip` that isn't `Unlisted:` check it's date. If that date is between September and December (inclusive) then the articles academic year is defined as the string `{Real Year} - {Real Year + 1}`. If the date is between January and August (inclusive) then the articles academic year is defined as the string `{Real Year - 1} - {Real Year}`.

This list is then used to generate the list of articles by academic year on the sidebar.

