STA-145-Final-Project
Replication package for STA-145 final project. I collected content ratings, reviews, and descriptions for the first season of selected Netflix TV shows and analyzed how these quantitative and qualitative variables correlate, assessing their statistical and practical significance.

Instructions

To access and use the script, open the "humphrk3-final_project.R" file, which contains the project code. To access the dataset, open the “data.csv” file.

Data

The data for this project were collected from Rotten Tomatoes. The variables of focus are the content rating and reviews for each show in the sample. The reviews represent the percentage of approved professional critic reviews from the specific source that are positive. The content rating represents the maturity rating the source assigned to each show. The ratings that were used are TV-G, TV-PG, TV-14, and TV-MA. TV-G represents a general audience, TV-PG suggests parental guidance, TV-14 means the content is unsuitable for those under 14, and TV-MA means the content is unsuitable for those under 17.

Operationalization

To operationalize the ratings, I went to Rotten Tomatoes and collected the ratings for each listed TV show.
This study uses a hand-selected sample of 258 Netflix shows through convenience sampling. For each show, I recorded its content ratings and critic review scores.
The first variable, reviews, is quantitative and operationally defined as the percentage of approved professional critic reviews (the Tomatometer) that are positive on Rotten Tomatoes. This variable uses a numerical scale from 0 to 100 percent, with scores under 60% being considered negative or “Rotten”, scores higher than 60% considered “Fresh”, and scores above 75% considered the most positive or “Certified Fresh.” According to Table I, the average review score is 86.97, with a standard deviation of 10.86, meaning the average reviews range from about 76 to 98.
The second variable, content_rating, is an ordinal qualitative variable, operationally defined as the show’s maturity rating, as observed on Rotten Tomatoes. This variable uses numerical/categorical coding and an ordinal measurement scale with 1=TV-G, 2=TV-PG, 3=TV-14, and 4=TV-MA. These ratings are operationally defined as follows: general audience, parental guidance suggested, content suitable for children under 14, and content suitable for those 17+.
To answer whether TV shows with different content ratings have different review scores, I will use a linear regression model that’s equivalent to a one-way ANOVA model to compare the average review scores across the different TV ratings.








To operationalize the ratings, I went to Rotten Tomatoes and collected the ratings for each listed TV show.


To operationalize the reviews, I also went to Rotten Tomatoes and collected the reviews that were listed under each show.
