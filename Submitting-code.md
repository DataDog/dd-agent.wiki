## Generic advice

* It's easier to have smaller changesets


### Bisectability


### Commit messages
Never use `git commit -m "Fixed stuff"`, it usually means that you will just write the very first thing that comes to mind without much thought.

Instead, the commit shortlog should focus on describing the change in a sane way (you can add a [flag] as in this other [naming convention](Conventions#github-titles).

The commit message should describe the reason for the change and extra details that will allow someone later on to understand in 5 seconds the same thing you've been working on for a day.

Examples, see:
  * https://github.com/DataDog/dd-agent/commit/44bc927aaaf2925ef081768b5888bbb20a5bb3bd
  * https://github.com/DataDog/dd-agent/commit/677417fe12b1914e4322ac2c1fd1645cb0f1de31
  * and if you like extremism, [this is for you](https://github.com/torvalds/linux/pull/17#issuecomment-5659933)

## New check

## Improving check