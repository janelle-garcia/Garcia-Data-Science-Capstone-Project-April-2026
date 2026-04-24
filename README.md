# Garcia-Data-Science-Capstone-Project-April-2026
JHU Data Science Capstone Project for Spring 2026

**LINK TO VIDEO EXPLANATION OF PROJECT:** https://drive.google.com/file/d/1SCUrWTBqA1hV4foIhT7izzViqiH4W43C/view?usp=sharing 

For my final project (and in celebration of scoring Harry Styles concert tickets this fall), I decided to create an app that analyzes Harry Styles's music. Specifically, this app analyzes his most streamed songs on Spotify, by referencing kworb.net. This website is frequently updated to analyze music around the world over many musical platforms. This app lets users explore his full discography by stream count, see which albums dominate total listens, and identify which songs are still trending today with real daily stream data.

Some key things I used to develop the app is HTML, which I am grateful to have been able to explore in my undergrad to make the application visually appealing. Poltly and pandas was also a key feature to help visualize the data and streamlit was used to execute. 

As stated earlier, the data was taken from a website that updates number of streams for all of Harry Styles's songs, 36 to be exact. The total number of streams per song, album association and release date is also included. These values were directly inputted. 

**Key Items and Features**
Some key items of the application are the cards on the top which highlights total streams, songs, daily streams, most popular song 
The top songs bar chart also shows the songs ranked by stream and are color coded by the album it comes from 
Pie chart of the albums to show album popularity and daily streams chart to show current song momentum of what's being played the most as of right now
Scatter plot of total streams versus daily streams to identify songs that are both all-time hits AND still trending 
Side bar filters to look up songs, filter by album and be more specific about the data. 

**Analysis & Take Aways**
Harry Styles has 7 songs that reached 1 billion streams, and his most popular album is *Fine Line*. His third album, *Harry's House* is a close second, with the help of his song, As It Was, which is the most streamed song out of his whole discography. *Aperture* which was released this past year, shows high daily activity relative to its low total, confirming it's a new release still climbing. 

**Improvement**
This project could be improved by addressing the limitations. One is that the data is static, so the data does not automatically refresh. This means that the number of streams easily becomes outdated. The prediction model for a billion streams also makes the assumption that the number of daily streams stays constant forever. This is not the case because songs can spike in popularity due to going viral, like *Sign of The Times* as it was recently featured in the film *Project Hail Mary* thus, impacting the average number of daily streams. This means the predicted dates for reaching a billion streams is simply an estimate. The top charts power formula is also simplified as it does not account for the newer songs that were just released. These songs, *Aperture* for example, will naturally have a higher amount of streams because everyone is playing it due to it being new, this makes it appear to have a stronger staying power than in longevity. 
