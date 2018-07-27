```go
// Note the Library is a Portfolio Specific Library, Should Not be used on Schemes
// Monte Carlo Simulation Algorithm :
// The inputs to the process are:
// 1) Start capital
// 2) Annual mean return taken from the (10 portfolios)
// 3) Annual mean standard deviation
// 4) Number of years (observations)
// 5) Number of simulations = 500 => This is what is configurable 

//
// Logic:
//
// 1) Generate monthly mean return = annual return / 12
// 2) Generate monthly standard deviation = annual standard deviation / (square root 12)
// 3) Generate N random numbers where N = (number of years * number of simulations) with mean = mean return, std = standard deviation in a matrix
// Which has number of years as rows and number of simulations as columns
//
// Investment.matrix[number of years, number of simulation]
//
// 4) Define NAV as another matrix with number of years as rows and number of simulations as columns
//
// Loop:
// For i = 1: number of years
// NAV (i+1) = NAV (i) *  Investment.matrix[i,]



```

