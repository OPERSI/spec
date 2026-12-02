# Contributing

Thank you for reading this far. OPERSI is an early draft, and it gets better every time someone who has handled failed payments tells us what we got wrong.

## Start with an issue

If something in the specification is wrong, unclear or missing, please open an issue before anything else. Say what you saw and, if you can, where you saw it: at a bank, at a merchant, in a switch or settlement report. A short note is fine. You don't need to propose a fix.

Please never post real customer data: no card numbers, account numbers, names or balances. Describe the case in your own words, or change the details.

## Pull requests

For small fixes, such as a typo or a broken link, you can open a pull request straight away. For changes to states, rules or what counts as proof, please open an issue first, so we can agree on the change before anyone rewrites the text.

Work on a branch named after the change, such as `fix/hold-wording` or `feat/hold-duration`, and open a pull request into `main`.

Every change to the specification is recorded in CHANGELOG.md.

## Commit messages

We write commits as `type(scope): what is now true`, all in lower case, with no full stop at the end.

Types:

- `feat`: new content, such as a rule, a state or an open question
- `fix`: something that was wrong is now right
- `docs`: clearer wording, same meaning
- `chore`: licence and housekeeping

The scope is the file: `spec`, `readme`, `changelog`, `licence`, `contributing`.

The line after the colon says what is true after the commit, not what you did. If the reason is not obvious, add a blank line and explain why in a few sentences. One change per commit.

Examples:

    fix(spec): a hold released without a debit is failed, in both places

    The draft described this case in two different ways. Both
    places now give the same state.

    feat(spec): an open question on how long a hold can last

    docs(readme): the link to the licence works again

These rules are a variant of [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/).

## Licence

By contributing, you agree that your contributions are published under the same licence as the project: Creative Commons Attribution 4.0 International (CC BY 4.0).
