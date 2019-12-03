# String Generators

## AllBadStrings

This is just a short cut for the generators BadLongStrings, BadStrings and LongStrings.


## AllXSSGenerator

This is just a short cut for the generators XSSBasicInput, XSSMultipleLinesInput and XSSOpenHTMLTagVariance.


## BadDate

This generator creates strings of dates in various formats.
The dates have either an invalid form or are part of the edge cases.


## BadFilenames

This generator creates filenames of different lengths and formats,
e.g. a long string followed by a "." or a string followed by many repetitions of the file extension ".doc".
They are taken from Peach.


## BadIpAddresses

This generator creates IPv4 addresses consisting of bad numbers for each part of an IPv4 address and with illegal combinations of "." and numbers.
They are taken from Peach.


## BadHostnames

This generator creates long hostnames, host names with sequences of "." and similar hostnames including top level domains.
They are taken from Peach.


## BadLongStrings

Bad long strings are strings that are long, up to 20,000 characters, and contain special characters, e.g. the null byte.
They are taken from Peach.


## BadLongUnicodeStrings

This generator creates a list of long Unicode strings that are taken from the fuzzer Peach.


## BadNumbersAsString

This generator provides the values of the generator BadNumbers as string values.


## BadPaths

Bad paths are created by combine different special purpose strings for filesystems, e.g. "." and ".." and combines them with directory separators from different operating systems, for instance "/" (from Linux), "\" (from Windows) and ":" (from MacOS).
They are taken from Peach.


## BadStrings

Bad strings are for instance strings with a special meaning for specific operating systems, e.g. "COM1:", and many other special purpose strings.
They are taken from Peach.


## BadTime

Provides a list of bad HTTP time strings. They are taken from Peach.


## BadUnicodeUtf8Strings

Description missing.


## CommandInjections

This generator creates some strings having the capability to reveal command injection weaknesses.
It is taken from Sulley.


## Delimiters

This generator creates usual delimiter values. It is taken from Sulley.


## FormatStrings

This generator creates some strings having the capability to reveal format string weaknesses.
It is taken from Sulley.


## HTMLFieldInput

This is just a short cut for the generators AllXSS, SQLInjections and SQLTimeBasedInjections.


## LongStrings

This generator creates by itself very long strings, e.g. 10,240 "A"s, and uses the LongSulleySringsGenerator.


## LongSulleyStringsGenerator

This generator creates very long strings based on Sulley’s class string.


## Poplar4DigitPinsGenerator

This generator creates the most popular four digit long pins.


## SpecialBadIpAddresses

This generator creates special formatted IP addresses.


## SpecialUnicodeBomStrings

This generator creates strings with special byte order marks.


## SQLInjections

This generator creates some strings having the capability to reveal SQL injection weaknesses.
It is taken from Sulley.


## SQLTimeBasedInjections

This generator creates strings having the capability to reveal time-based SQL injection weaknesses.


## UnicodeBomStrings

This generator creates different combination of Unicode byte-order-markers of different lengths.


## XMLInjectionsGenerator

This generator creates strings that can detect XML injection vulnerabilities.


## XSSBasicInputGenerator

This generator creates strings that can detect XML injection vulnerabilities.


## XSSMultipleLinesInputGenerator

This generator creates strings that can detect XML injection vulnerabilities.


## XSSOpenHTMLTagVariance

This generator creates strings that can detect XML injection vulnerabilities.