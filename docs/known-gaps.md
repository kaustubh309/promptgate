# Known gaps

Private data that PromptGate can miss today:

- Names that are not in the list and have no clue, such as "Tell Zubin to come"
- A PAN typed with spaces, such as "ABCPE 1234 F"
- Card or Aadhaar numbers with a typing mistake, because the checksum fails
- Numbers written in words, or split by dots

Safe text that may be masked by mistake:

- A 10-digit order number that starts with 6 to 9

The second scan uses the same finders. It catches mistakes in our masking code,
not kinds of data that the finders do not know.
