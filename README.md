# Ranking-a-Stock-Watchlist-with-Selection-Sort

## Objective
This project builds a Python program that ranks a stock watchlist by price or by percent change for the day. Each stock is stored with a ticker symbol, a price, and a percent change, and the program sorts the watchlist by whichever field is selected. The project reuses the selection sort class from an earlier assignment and includes a timing experiment that checks how its running time grows as the watchlist gets larger.

## Skills Learned
- Making a custom Stock class compare itself using __lt__ and __eq__
- Using Python's @total_ordering decorator so a sort works with the new class
- Switching a sort between two fields with a class-level sortBy setting
- Checking sort results with a utility that confirms a list is sorted
- Measuring selection sort's running time for watchlists from 500 to 4000 stocks
- Using a trendline and R² value to compare measured growth with expected growth

## Tools Used
- Python 3.13.14, including the @total_ordering decorator
- IDLE, used to run the ranker and the growth analysis and to view the output
- Excel, used to graph the mean times and add the trendline
- Claude and ChatGPT, used as disclosed in the assignment

## Steps

### Part 1: Program Overview
The watchlist program stores each stock with a ticker, a price, and a percent change for the day. The ranker can sort the watchlist from cheapest to most expensive, or from the biggest daily loser to the biggest daily gainer.

### Part 2: Making the Stock Class Sortable
The Stock class in Stock.py compares itself to other stocks. The __lt__ method returns true when one stock's sort value is smaller than another's. The _sortValue() method reads whichever field is set in Stock.sortBy, which is "price" or "percentChangeToday". Because the class can compare itself, the SelectionSort class from the earlier assignment could be reused without changes.

![Ref 1: Source code for the __lt__ method in the Stock class, which compares the sort value of two stocks.](images/ref1.png)
*Ref 1: Source code for the __lt__ method in the Stock class, which compares the sort value of two stocks.*

### Part 3: Ranking the Watchlist
StockWatchlistRanker sorts the same watchlist two ways. It sets Stock.sortBy to "price" for the cheapest-to-most-expensive view and to "percentChangeToday" for the biggest-loser-to-biggest-gainer view. Both times it calls SelectionSort, and StockUtility.py confirms each result with isSortedByPrice() and isSortedByPercentChange(). Both checks returned True. In the price view, NVDA at $118.34 moved to the top. In the percent change view, TSLA at -3.42% moved to the top and NVDA at +4.91% moved to the bottom.

![Ref 2: IDLE Shell output from StockWatchlistRanker, showing the watchlist before and after sorting by price and by percent change, with both checks returning True.](images/ref2.png)
*Ref 2: IDLE Shell output from StockWatchlistRanker, showing the watchlist before and after sorting by price and by percent change, with both checks returning True.*

### Part 4: Growth Experiment
The growth analysis ran selection sort on watchlists of 500, 1000, 1500, 2000, 2500, 3000, 3500, and 4000 stocks, with 41 trials at each size. The mean time rose from 28.86 ms at 500 stocks to 1570.91 ms at 4000 stocks.

![Ref 3: IDLE Shell output from the selection sort growth analysis, showing the minimum, maximum, mean, and confidence interval for watchlist sizes from 500 to 4000 with 41 trials each.](images/ref3.png)
*Ref 3: IDLE Shell output from the selection sort growth analysis, showing the minimum, maximum, mean, and confidence interval for watchlist sizes from 500 to 4000 with 41 trials each.*

### Part 5: Order of Growth
The trendline on the mean times is y = 0.0002x^1.9211, with an R² of 0.9987. Each time the watchlist size doubles, the mean time grows by a factor of about 3.6 to 4.2. Those ratios are close to 4, which matches the O(n²) growth expected from selection sort. The chart in Ref 4 is cropped from the assignment's Excel graph.

![Ref 4: Trendline chart of mean time against watchlist size for selection sort, with the equation y = 0.0002x^1.9211 and R² of 0.9987.](images/ref4.png)
*Ref 4: Trendline chart of mean time against watchlist size for selection sort, with the equation y = 0.0002x^1.9211 and R² of 0.9987.*

### Part 6: Reflection
Making the Stock class compare itself let the same sorting code rank the watchlist by two different fields. The timing results matched the expected growth of selection sort, and the high R² value shows that the trendline fits the measured means closely. The program's sort checks confirmed each ranking.
