# General

## Discussions

* It's preferable that discussions take place on appropriate GitHub issues/PRs so that anyone can participate. If an offline discussion occurs, when summarizing the result in the issue/PR, care should be taken not to interfere subsequent participation of external people in the discussion.
* The conclusion of a discussion, if applicable to a broad scope of development rather than only to a local part, shall be written in this wiki.

## API

* Keyword-only arguments are preferred over positional in principle, because they're more tolerant to API change.
For example, it requires quite a burden to deprecate a positional argument. All of the succeeding arguments, if they were positional too, must be converted to keyword-only, which may affect unnecessarily large population of users.
Of course there are cases positional arguments are more appropriate, but that may require some reasoning.
Note that it's easy to make keyword-only arguments to positional afterwards. 

# ChainerX

## API

* Non-pure-reduction routines*, although common in the field of DL, such as _mean squared error_, are better excluded from ChainerX as long as the non-reduction variant, in this case _squared error_ is provided. Please see this [comment](https://github.com/chainer/chainer/pull/7063#issuecomment-496087996). To elaborate, basically any routine in ChainerX might be a candidate for any reduction (not just mean, but max, min, etc.). As pure-reduction routines such as _mean, max, min_, etc. are provided in ChainerX, this is possible without any dedicated non-pure-reduction routines. Also note that when performing a reduction, it should be possible to specify over which axes the reduction should take place. This further complicates interfaces. *_Pure-reduction routines: Routines that by definition perform reduction. Non-pure-reduction routines: Routines that are well defined without reduction._ (Reference https://github.com/chainer/chainer/issues/8106).