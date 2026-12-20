# awesome-gatsby

Gatsby resources and an evaluation exercise.

**Developer preview · MIT**

## Reference shelf

- [www.gatsbyjs.com/docs](https://www.gatsbyjs.com/docs/)
- [www.gatsbyjs.com/plugins](https://www.gatsbyjs.com/plugins/)
- [graphql.org/learn](https://graphql.org/learn/)
- [gatsbyjs/gatsby](https://github.com/gatsbyjs/gatsby)

## Practical comparison

Generate a detail page for each article slug. Introduce a duplicate slug and reject it before output.

Compare a full clean build and an incremental rebuild after editing one post.

Record both implementations, input fixtures, exact versions and observed results in a pull request. The [resource file](resources.json) is searchable with `python3 check.py keyword`. Checks validate local formatting and README coverage. External availability and versions need separate review.

## Check locally

```sh
python3 check.py
```

See [next steps](ROADMAP.md) and [contribution guidance](CONTRIBUTING.md).
