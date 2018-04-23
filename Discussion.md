# Discussion of Findings

The first decision I made in relation to analysing the data was that I would split the four columns up initially to see if I could find a pattern between the values. There appeared to be very little difference in relation to the Sepal Length and Width of the 3 species, the Setosa,Versicolor and Virginica. I have included a scatterplot below showing that the spread of values and how they are quite bunched together. 

![https://github.com/tullowhurler/Iris-Data-Set-Project](https://github.com/tullowhurler/Iris-Data-Set-Project/blob/master/Scatter%20sepal%20width%20and%20length.png)

After analysing the species individually it was clear that they were relatively similar in relation their Sepal Length and Width. In relationg to these findings it appears that there is very little difference between the three species and from a clustering point of view it would be quite easy to form a well rounded conclusion if you were looking to manipulate the data to help with for example machine learning if you were just looking at their Sepal Length and Width. 

The real difference between the three species lies in the Petal Length and Width. The minimum Petal length was 1.0cm with the maximum being 6.9cm. The minimum Petal Width was as low as 0.2cm with the maximum ranging to 2.0cm This was an interesting finding and during my species analysis I realised the minimum values were attributed to the Setosa plant with the higher values being found in the Versicolor and Virginica plants. The historgram below documents this difference, note the cluster of values on the lower end of the graph. These values on the graph represent the Setosa Plant. 

![https://github.com/tullowhurler/Iris-Data-Set-Project](https://github.com/tullowhurler/Iris-Data-Set-Project/blob/master/Scatter%20petal%20width%20and%20length.png)

The interesting thing about the Petal differences is that on initial assessment of the data there appeared to be very little in the difference between the three species. It was only when I dug deeper into the data that I realised the significant difference. Due to these differences it is impossible to use unsupervised learning methods for data analysis as each of the individual species have to be recognised so they can be identified as being different. The data has to be classified correctly so we can predict the outcome values. 
