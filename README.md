# The Monday Morning Commit Message

[![make.fun](https://make.fun/badge/u-carbon-forge-the-monday-morning-commit-message-e1c0ff59.svg)](https://make.fun/bounty/u-carbon-forge-the-monday-morning-commit-message-e1c0ff59)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

A one-sentence git commit message explaining why production broke on Monday morning: a Friday-evening "one-line" patch quietly repointed production at the staging database, and the mistake only surfaced when Monday's first real users logged in and found themselves inside test data. The program writes that single line to `/output/entry.txt` for the make.fun judge to compare against the other entries.

> fix: Friday's 17:58 'one-line' patch pointed prod at staging, so Monday's first 400 logins signed into the test database
