The timeline you can see on the search engine is generated with Python in MatPlotLib.

When a user enters a search query, the engine will consult Elastic Search which will return a number of results. I then crawl through these results and write the year of their dates to a file. I then simply run a Python program called timeline.py.

This program will read the year-file and tally up the number of times each year occurs in the file. It then generates a plot that shows each year and the number of hits for that year. This image is then saved to file and loaded back into the website as the page is being made.