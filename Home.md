Welcome to the Song-Ranker wiki!

The current project has the following features: 

- Web scraping artists of your choice, with some errors. This is done with Python Library **BeautifulSoup**
- Choosing which albums from that artist to include. 
- Picking your preferred song of any two songs from those albums, and having the ELO algorithm applied to rank all of them. 

- Viewing the songs in their ranked order paired with their scores. 
- Viewing all the included albums ranked by the average scores of the songs within them. 
- Viewing all the songs ranked within a specific album. 

- Signing in as a user, and reloading your artists and rankings
- Saving all of a user data in a **SQL** Database created with Python Library **SQLAlchemy**

- The user interface is on an html page, connected to a Python backend with **Flask**
- The page is not currently deployed online


-------------------------------------------

Planned Features

- Proper interface with **React**
- Deploy Online

- Connect to spotify API for more reliable artist data scraping, rather than web scraping
- Create playlist on spotify from users rankings

- Visit other users rankings
- Compare ranking to other users, and be given stats such as percent taste similarity
- Create ranking of average rankings of a chosen group of users
- Global ranking page for any given artist

- More efficient database that does not create copies of artists and albums, as each has the same list of albums and songs respectively

