GoRest API Tests (Bruno)

A Bruno collection running against the GoRest public API.

Contents

Smoke – a quick check that the API responds.
Users CRUD – the full user lifecycle, chained: create, read, update,
delete, then a check that the user is gone.
POST – nested resources (post, comment, todo) created under a user.
Negative-Tests – missing auth, expired and invalid tokens, a non-existent
resource, and validation errors.


Running

You need a GoRest token (generate one from your account) and put it into the
prod environment.

npm install -g @usebruno/cli
bru run --env prod

To run a single folder:

bru run "Users CRUD" --env prod
