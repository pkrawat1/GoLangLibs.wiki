## Motivation

One of the `fintech` projects I worked on, had a requirement to generate future predictions for a given mutual fund portfolio.

I tackled the problem to implement this in `ruby`, since the entire application was a `rails` app.
Everything was going fine, but the graph we were generating had not enough points to draw a going curve. Due to which we had to experiment with increasing the number of simulations from `500` to `50000` times.

The day we ran `50,000` simulations, the entire system hang up for `~3.5 mins`.

