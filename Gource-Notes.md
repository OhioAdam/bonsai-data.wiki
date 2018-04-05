Much of the data flow for Bonsai Data follows the flow used by Gource.

Take the Git-log of a github repository. Like so:

`1501098795|Stuart Farmer|A|/__pycache__/accounts.cpython-36.pyc`\b
`1501098795|Stuart Farmer|A|/__pycache__/utils.cpython-36.pyc`\n
`1501098795|Stuart Farmer|A|/accounts.py`\t
`1501098795|Stuart Farmer|A|/contract_templates/fixed_supply_token.tsol`
`1501098795|Stuart Farmer|A|/contracts.py`
`1501098795|Stuart Farmer|A|/genesis.py`
`1501098795|Stuart Farmer|A|/utils.py`
`1501102687|James Munsch|M|/contracts.py`
`1501102895|jmunsch|A|/api/hadron_ledger/.DS_Store`
`1501102895|jmunsch|A|/api/hadron_ledger/docker-compose.yaml`
`...|...|...|...|...`

Then simply read that file in to the program, and everything procedurally runs from there, [like so](https://youtu.be/zzLQTOXnvCE).