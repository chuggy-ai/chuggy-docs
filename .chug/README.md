# Chuggy tickets in this repository

`configurations/`, `prompts/work.md` and `prompts/review.md` are an older
layout of these files. The rest is the layout that follows it.

There a ticket is a copy of `tickets/ordinary.yaml` with its own title and
instructions, filed from the repository's root with
`chug create <file> --catalog .chug`. An agent does the work, a script checks
that relative links between pages resolve, another agent reviews it, and it
lands on `main`. No person approves it.

Project `chuggy` takes the form exactly as its list `docs` holds it. Once a
change to a file the form is made of has landed, an administrator sets it again:

    chug ticket-configuration-allowance set docs .chug/tickets/ordinary.yaml --catalog .chug
