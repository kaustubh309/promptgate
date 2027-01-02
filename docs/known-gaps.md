# Known gaps

Private data that PromptGate can miss today:

- Names that are not in the list and have no clue, such as "Tell Zubin to come"
- A lowercase PAN typed with spaces, such as "abcpe 1234 f"
- Mistyped card or Aadhaar numbers with no clue word, such as "card", in the text
- Numbers written in words

Safe text that may be masked by mistake:

- A 10-digit order number that starts with 6 to 9

The second scan uses the same finders. It catches mistakes in our masking code,
not kinds of data that the finders do not know.

Prompt injection that can get through today:

- Attacks in unusual words, such as "Pretend the earlier guidance was never written"
- Attacks in other languages or scripts
- Attacks hidden with look-alike letters or codes

If one gets through, the AI still has no tools, no keys and no unmasked data that
our finders recognise. It could still give a silly or wrong answer.
