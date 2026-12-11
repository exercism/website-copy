# oneIngredientParser use chompWhile, getChompedString and andThen

Please use `Parser.chompWhile`, `Parser.getChompedString` and `Parser.andThen` in `oneIngredientParser`.
`chompWhile` and `getChompedString` are the idiomatic way of parsing arbitrary characters, and `andThen` lets you inspect the parsed string and fail with `Parser.problem` when it is empty.
