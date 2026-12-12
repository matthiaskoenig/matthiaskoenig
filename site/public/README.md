# matthiaskoenig.github.io

This repository only holds the **built** site. Do not edit it by hand: every
deployment replaces the whole branch.

The source, including how to run and edit the site, is in
[matthiaskoenig/matthiaskoenig](https://github.com/matthiaskoenig/matthiaskoenig)
(folder `site/`). It is built and pushed here by the *Deploy site* GitHub
Action on every merge into `main` and once a week.

## slidesim redirects

`slidesim/` holds redirects to the renamed project Voxstrata. Its pages live in
`site/public/slidesim/` in the source repository.

Never create a repository named `slidesim`, which would shadow these pages and
end GitHub's redirect of the git URLs.
