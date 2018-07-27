## Motivation

One of the `fintech` projects I worked on, had a requirement to generate future predictions for a given mutual fund portfolio.

I tackled the problem to implement this in `ruby`, since the entire application was a `rails` app.
Everything was going fine, but the graph we were generating had not enough points to draw a going curve. Due to which we had to experiment with increasing the number of simulations from `500` to `50000` times.

The day we ran `50,000` simulations, the entire system hang up for `~3.5 mins`. Then we realised this is not an ideal solution to handle the problem.

That time, I already had some experience with golang programming language. Already having an experience with golang running on AWS lambda's I thought why not created a small executable for this `Monte Carlo` algorithm. It also supports concurrency, which was a huge plus for this kind of problem.

That's how started with this small piece of [code](https://github.com/pkrawat1/GoLangLibs/blob/master/monte_carlo.go) in go.


Writing the algorithm was pretty easy, since already had that in ruby code.
It was the part where I need to divide the simulations into several tasks, that could be run in parallel.

This is where I used `go routines` with `wait groups` to work in parallel and wait for dependent tasks to finish first to go to next `wait group`.

