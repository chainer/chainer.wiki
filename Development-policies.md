## Discussions

* It's preferable that discussions take place on appropriate GitHub issues/PRs so that anyone can participate. If an offline discussion occurs, when summarizing the result in the issue/PR, care should be taken not to interfere subsequent participation of external people in the discussion.
* The conclusion of a discussion, if applicable to a broad scope of development rather than only to a local part, shall be written in this wiki.

## API

* Keyword-only arguments are preferred over positional in principle, because they're more tolerant to API change.
For example, it requires quite a burden to deprecate a positional argument. All of the succeeding arguments, if they were positional too, must be converted to keyword-only, which may affect unnecessarily large population of users.
Of course there are cases positional arguments are more appropriate, but that may require some reasoning.
Note that it's easy to make keyword-only arguments to positional afterwards.