# A shop, and a pull request that changes its prices

Two rules of an imaginary shop, written in [Quodlang](https://quod-lang.github.io/quodlang/): what an order costs
([price.quod](rules/price.quod)), and what is given back when it is returned ([refund.quod](rules/refund.quod)).

A [pull request](../../pulls) gives partners a better discount. The diff is one number.
[Quodlang diff](https://github.com/quod-lang/quod-diff-action) answers under it: who pays less, who pays more, and what is proved about it.

The whole setup is [one file](.github/workflows/quodlang.yml). To try your own change, clone this repository, or change the rule
[in the browser](https://quod-lang.github.io/quodlang/diff/).
