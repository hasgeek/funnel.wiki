Available API for funnel
------
- `https://funnel.hasgeek.com/<name>/json` - Returns all Proposal for the event in json format.

*Output Structure*

```
{
sections: [], List of dictionary containing section details like name, description, title
proposals: [], list of all proposal where each proposal is dictionary
space: {} dictionary containing datelocation, name, status, title
}
```

E.G. `https://funnel.hasgeek.com/jsfoo2013/json`


- `https://funnel.hasgeek.com/<name>/<slug>/json` - Returns details of specific proposal.

JSON contains following fields

`links`, `proposer`, `votes_count`, `votes_groups`, `id`, `confirmed`,`requirements`,
 `title`, `section`, `votes_bydate`, `comments`, `speaker`, `objective`, `type`,
 `email`, `bio`, `description`, `votes`, `slides`, `phone`, `name`, `level`,
 `url`,`submitted`

E.G: `https://funnel.hasgeek.com/jsfoo2013/858-coffee-for-the-language-of-the-web/json`

*Space Status*

```
DRAFT = 0
SUBMISSIONS = 1
VOTING = 2
JURY = 3
FEEDBACK = 4
CLOSED = 5
REJECTED = 6
```

