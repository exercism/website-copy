# priceParser use symbol

Consider using `Parser.symbol` to parse `"€"` in `priceParser`.
`Parser.keyword` is meant for words that must not be followed by more letters, such as `let` or `in`, whereas `Parser.symbol` is meant for exactly this kind of character.
