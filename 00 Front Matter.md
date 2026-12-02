# About this document

A set of threat hunting notes and detection queries for Spectra Analyze and Intelligence Advanced Search. 


# Conventions

- Shaded monospaced blocks are Analyze queries. Text in angle brackets, such as <sha1> or <domain>, is a placeholder to be replaced.
- A query is limited to 1024 characters.
- Operators AND, OR, and NOT are case-insensitive. AND is the default between terms.
- Date modifiers in Advanced Search are counted from the point of view of recency, which is the opposite of how age is usually written. `firstseen:7d+` means first seen within the last seven days, and `firstseen:7d-` means first seen more than seven days ago. The same applies to `lastseen` and `lastanalysis`.
- References in quotation marks, such as "Command and Control and Beaconing" (section 6.1), point to another section of this document.
