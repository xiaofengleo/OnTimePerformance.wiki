# Welcome to the OnTimePerformance wiki!

This is an assignment I came across when applying for a data scientist job. The goal of it is to demonstrate ability to derive meaningful insights from a real ­world data set, and, to showcase your creativity and analytical rigor in generating and testing hypotheses. The task is to formulate a clear research framework, questions, and findings.
The data set is accessible at (http://www.transtats.bts.gov/DL_SelectFields.asp?Table_ID=236&DB_Short_Name=On-Time). It covers passenger airline travel within the United States from 1987 to the present and can be accessed here. 

### Problem: 
imagine working as data scientist at an Airlines company and are given the problem of comparing and optimizing performance for that company. 


### Data set: 
On-Time Performance data,  downloaded from Bureau of Transportation Statistics, covers passenger airline travel within the United States from January 2011 to March 2016. The data can be only downloaded month by month, so for time reason, only data from January 2011~ March 2016 are downloaded in a manual way. For simplicity, only 32 features were selected when downloading, as shown below:
 [1] "YEAR"                  "QUARTER"               "MONTH"                
 [4] "DAY_OF_MONTH"          "DAY_OF_WEEK"           "FL_DATE"              
 [7] "UNIQUE_CARRIER"        "AIRLINE_ID"            "CARRIER"              
[10] "FL_NUM"                "ORIGIN_AIRPORT_ID"     "ORIGIN_AIRPORT_SEQ_ID"
[13] "ORIGIN_CITY_MARKET_ID" "ORIGIN"                "ORIGIN_CITY_NAME"     
[16] "ORIGIN_STATE_ABR"      "ORIGIN_STATE_NM"       "DEST_AIRPORT_ID"      
[19] "DEST_AIRPORT_SEQ_ID"   "DEST_CITY_MARKET_ID"   "DEST"                 
[22] "DEST_CITY_NAME"        "DEST_STATE_ABR"        "DEST_STATE_NM"        
[25] "CRS_DEP_TIME"          "DEP_TIME"              "DEP_DELAY"            
[28] "DEP_DELAY_NEW"         "ARR_TIME"              "ARR_DELAY"            
[31] "ARR_DELAY_NEW"         "X"

## Code:
> library(lubridate)  
> library(dplyr)   
> library(ggplot2)

> data201601 <- read.csv('201601.csv')   
> data201602 <- read.csv('201602.csv')   
> data201603 <- read.csv('201603.csv')   
> data201512 <- read.csv('201512.csv')   
> data201511 <- read.csv('201511.csv')   
> data201510 <- read.csv('201510.csv')   
> data201509 <- read.csv('201509.csv')   
> data201508 <- read.csv('201508.csv')   
> data201507 <- read.csv('201507.csv')   
> data201506 <- read.csv('201506.csv')   
> data201505 <- read.csv('201505.csv')   
> data201504 <- read.csv('201504.csv')   
> data201503 <- read.csv('201503.csv')   
> data201502 <- read.csv('201502.csv')   
> data201501 <- read.csv('201501.csv')   
> data201412 <- read.csv('201412.csv')   
> data201411 <- read.csv('201411.csv')   
> data201410 <- read.csv('201410.csv')   
> data201409 <- read.csv('201409.csv')   
> data201408 <- read.csv('201408.csv’)   
> data201407 <- read.csv('201407.csv’)   
> data201406 <- read.csv('201406.csv')   
> data201405 <- read.csv('201405.csv')   
> data201404 <- read.csv('201404.csv')   
> data201403 <- read.csv('201403.csv')   
> data201402 <- read.csv('201402.csv')   
> data201401 <- read.csv('201401.csv')   
> data201312 <- read.csv('201312.csv')   
> data201311 <- read.csv('201311.csv')   
> data201310 <- read.csv('201310.csv')   
> data201309 <- read.csv('201309.csv')   
> data201308 <- read.csv('201308.csv')   
> data201307 <- read.csv('201307.csv')   
> data201306 <- read.csv('201306.csv')   
> data201305 <- read.csv('201305.csv')   
> data201304 <- read.csv('201304.csv')   
> data201303 <- read.csv('201303.csv')   
> data201302 <- read.csv('201302.csv')   
> data201301 <- read.csv('201301.csv')   
> data201212 <- read.csv('201212.csv')   
> data201211 <- read.csv('201211.csv')   
> data201210 <- read.csv('201210.csv')   
> data201209 <- read.csv('201209.csv')   
> data201208 <- read.csv('201208.csv')   
> data201207 <- read.csv('201207.csv')   
> data201206 <- read.csv('201206.csv')   
> data201205 <- read.csv('201205.csv')   
> data201204 <- read.csv('201204.csv')   
> data201203 <- read.csv('201203.csv')  
> data201202 <- read.csv('201202.csv')  
> data201201 <- read.csv('201201.csv')  
> data201101 <- read.csv('201101.csv')  
> data201102 <- read.csv('201102.csv')  
> data201103 <- read.csv('201103.csv')  
> data201104 <- read.csv('201104.csv')  
> data201105 <- read.csv('201105.csv')  
> data201106 <- read.csv('201106.csv')  
> data201107 <- read.csv('201107.csv')  
> data201108 <- read.csv('201108.csv')  
> data201109 <- read.csv('201109.csv')  
> data201111 <- read.csv('201111.csv')  
> data201110 <- read.csv('201110.csv')  
> data201112 <- read.csv('201112.csv')  
> data2011 <- rbind(data201101,data201102,data201103,data201104,data201105,data201106,data201107,data201108,data201109,data201110,data201111,data201112)  
> data2012 <- rbind(data201201,data201202,data201203,data201204,data201205,data201206,data201207,data201208,data201209,data201210,data201211,data201212)  
> data2013 <- rbind(data201301,data201302,data201303,data201304,data201305,data201306,data201307,data201308,data201309,data201310,data201311,data201312)  
> data2014 <- rbind(data201401,data201402,data201403,data201404,data201405,data201406,data201407,data201408,data201409,data201410,data201411,data201412)  
> data2015 <- rbind(data201501,data201502,data201503,data201504,data201505,data201506,data201507,data201508,data201509,data201510,data201511,data201512)  
> data2016 <- rbind(data201601,data201602,data201603)  

1 Show carriers’ flight map in 2016  
To plot the fight map of the top 6 companies, additionally download the aviation support table: Master Coordinate(http://www.transtats.bts.gov/DL_SelectFields.asp?Table_ID=288).    
It has the  AirportID column, which can be used to build connection with the  On-Time Performance take, which also has the AirportID column.   
AirportID  
An identification number assigned by US DOT to identify a unique airport. Use this field for airport analysis across a range of years because an airport can change its airport code and airport codes can be reused.  

It also has the Longitude and Latitude Column, which are useful to mark the airport in the map.

Here goes the code to pot the flight maps.
> library(maps)  
> data2016top6subAA2 <- data2016top6 %>%  
+ filter(CARRIER =='AA')  
> pal <- colorRampPalette(c("#f2f2f2", "black"))  
> colors <- pal(1000)   

> row2016AA <- nrow(data2016top6subAA)  
> by_origin_dest <- ddply(data2016top6subAA,c("ORIGIN_AIRPORT_ID","DEST_AIRPORT_ID"),summarise,N=length(CARRIER))   

> xlim <- c(-171.738281, -56.601563)   
> ylim <- c(12.039321, 71.856229)   
> map("world", col = "#f2f2f2", fill = FALSE, bg = "#191980", lwd = 0.1, xlim = xlim, ylim = slim)   

>for( j in 1: nrow( head( data2016top6subAA,5000))) {   
oairport<- mastercoordinate[mastercoordinate$AIRPORT_ID == data2016top6subAA[j,]$ORIGIN_AIRPORT_ID,]   
dairport<- mastercoordinate[mastercoordinate$AIRPORT_ID == data2016top6subAA[j,]$DEST_AIRPORT_ID,]   
inter<- gcIntermediate(c(oairport[1,]$LONGITUDE,oairport[1,]$LATITUDE),     c(dairport[1,]$LONGITUDE,dairport[1,]$LATITUDE),n=100)   
wantedline <- by_origin_dest %>% filter(ORIGIN_AIRPORT_ID == oairport$AIRPORT_ID & DEST_AIRPORT_ID == dairport$AIRPORT_ID)   
//print(wanted line)   
cnt <- wantedline$N  
//print(cnt)   
colindex <- round((cnt/maxcnt)*length(colors))   
//print(colander)   
lines(inter,col= colors[colindex[[1]]],lwd=0.8)   
}   


2 Show the coverage of each carrier according to the number of flight records in each year.    
> tab2016 <- table(data2016[,'CARRIER'])    
> pie(tab2016,labels = names(tab2016),main="Occupation of Airlines from January 2016 to March 2016")   

> tab2015 <- table(data2015[,'CARRIER'])  
> pie(tab2015,labels = names(tab2015),main="Occupation of Airlines in 2015")   

> tab2014 <- table(data2014[,'CARRIER'])   
> pie(tab2014,labels = names(tab2014),main="Occupation of Airlines in 2014")   
> tab2013 <- table(data2013[,'CARRIER'])   
> pie(tab2013,labels = names(tab2013),main="Occupation of Airlines in 2013")   
> tab2012 <- table(data2012[,'CARRIER'])   
> pie(tab2012,labels = names(tab2012),main="Occupation of Airlines in 2012")   
> tab2011 <- table(data2011[,'CARRIER'])   
> pie(tab2011,labels = names(tab2011),main="Occupation of Airlines in 2011")   


3 What is the range of departure delay of top six Airlines Co. in  year 2016, 2015, 2014, 2013, 2012 and 2011? 

> top6_2015 <- c("WN","DL","AA","OO","EV","UA")   
> top6_2014 <- c("WN","DL","EV","OO","AA","UA")   
> top6_2013 <- c("WN","DL","EV","OO","AA","UA")   
> top6_2012 <- c("WN","EV","DL","OO","UA","AA")   
> top6_2011 <- c("WN","DL","OO","AA","MQ","XE")   

> data2016top6 <- data2016 %>% filter(CARRIER %in% top6_2016)  
> data2015top6 <- data2015 %>% filter(CARRIER %in% top6_2015)  
> data2014top6 <- data2014 %>% filter(CARRIER %in% top6_2014)  
> data2013top6 <- data2013 %>% filter(CARRIER %in% top6_2013)  
> data2012top6 <- data2012 %>% filter(CARRIER %in% top6_2012)  
> data2011top6 <- data2011 %>% filter(CARRIER %in% top6_2011)  

> data2016top6$CARRIER <- factor(data2016top6$CARRIER,levels = c("WN","AA","DL","OO","EV","UA"))   
> data2015top6$CARRIER <- factor(data2015top6$CARRIER,levels = c("WN","DL","AA","OO","EV","UA"))   
> data2014top6$CARRIER <- factor(data2014top6$CARRIER,levels = c("WN","DL","EV","OO","AA","UA"))   
> data2013top6$CARRIER <- factor(data2013top6$CARRIER,levels = c("WN","DL","EV","OO","AA","UA"))   
> data2012top6$CARRIER <- factor(data2012top6$CARRIER,levels = c("WN","EV","DL","OO","UA","AA"))   
> data2011top6$CARRIER <- factor(data2011top6$CARRIER,levels = c("WN","DL","OO","AA","MQ","XE"))   


> boxplot(ARR_DELAY ~ CARRIER,data = data2016top6,main = "Range of Arrive Delay of top 6 Airlines in 2016",varwidth = TRUE,notch = TRUE,col = 2:6,xlab="Carriers",ylab="Arrive Delay")   
> boxplot(ARR_DELAY ~ CARRIER,data = data2015top6,main = "Range of Arrive Delay of top 6 carriers in 2015",varwidth = TRUE,notch = TRUE,col = 2:6,xlab="Carriers",ylab="Arrive Delay")   
> boxplot(ARR_DELAY ~ CARRIER,data = data2014top6,main = "Range of Arrive Delay of top 6 carriers in 2014",varwidth = TRUE,notch = TRUE,col = 2:6,xlab="Carriers",ylab="Arrive Delay")   
> boxplot(ARR_DELAY ~ CARRIER,data = data2013top6,main = "Range of Arrive Delay of top 6 carriers in 2013",varwidth = TRUE,notch = TRUE,col = 2:6,xlab="Carriers",ylab="Arrive Delay")  
> boxplot(ARR_DELAY ~ CARRIER,data = data2012top6,main = "Range of Arrive Delay of top 6 carriers in 2012",varwidth = TRUE,notch = TRUE,col = 2:6,xlab="Carriers",ylab="Arrive Delay")  
> boxplot(ARR_DELAY ~ CARRIER,data = data2011top6,main = "Range of Arrive Delay of top 6 carriers in 2011",varwidth = TRUE,notch = TRUE,col = 2:6,xlab="Carriers",ylab="Arrive Delay")    


> data2016top6$CARRIER <- factor(data2016top6$CARRIER,levels = c("WN","AA","DL","OO","EV","UA"))    
> data2015top6$CARRIER <- factor(data2015top6$CARRIER,levels = c("WN","DL","AA","OO","EV","UA"))     
> data2014top6$CARRIER <- factor(data2014top6$CARRIER,levels = c("WN","DL","EV","OO","AA","UA"))  
> data2013top6$CARRIER <- factor(data2013top6$CARRIER,levels = c("WN","DL","EV","OO","AA","UA"))      
> data2012top6$CARRIER <- factor(data2012top6$CARRIER,levels = c("WN","EV","DL","OO","UA","AA"))     
> data2011top6$CARRIER <- factor(data2011top6$CARRIER,levels = c("WN","DL","OO","AA","MQ","XE"))    
> boxplot(ARR_DELAY ~ CARRIER,data = data2015top6,main = "Range of Arrive Delay of top 6 carriers in 2015",varwidth = TRUE,notch = TRUE,col = 2:6,xlab="Carriers",ylab="Arrive Delay")    
> boxplot(DEP_DELAY ~ CARRIER,data = data2015top6,main = "Range of Departure Delay of top 6 carriers in 2015",varwidth = TRUE,notch = TRUE,col = 2:6,ylab="Departure Delay")     
> boxplot(DEP_DELAY ~ CARRIER,data = data2015top6,main = "Range of Departure Delay of top 6 carriers in 2015",varwidth = TRUE,notch = TRUE,col = 2:6,ylab="Departure Delay",names=top6_2015)     
> boxplot(DEP_DELAY ~ CARRIER,data = data2016top6,main = "Range of Departure Delay of top 6 carriers in 2016",varwidth = TRUE,notch = TRUE,col = 2:6,ylab="Departure Delay",names=top6_2016)   

> boxplot(ARR_DELAY ~ CARRIER,data = data2016top6,main = "Range of Arrival Delay of top 6 carriers in 2016",varwidth = TRUE,notch = TRUE,ylab="Arrival Delay(in minutes, early arrival show negative numbers.)",names=top6_2016,col=c("red","green","deepskyblue","yellow","orange","darkred"))   


4 What is the range of departure delay of the top six companies in year 2016, 2015, 2014, 2013, 2012 and 2011? 

> boxplot(DEP_DELAY ~ CARRIER,data = data2015top6,main = "Range of Departure Delay of top 6 carriers in 2015",varwidth = TRUE,notch = TRUE,col = 2:6,ylab="Departure Delay")   

> par(mfrow=c(3,2))    
> boxplot(DEP_DELAY ~ CARRIER,data = data2016top6,main = "Range of Departure Delay of top 6 airlines in 2016",varwidth = TRUE,notch = TRUE,ylab="Departure Delay",names=top6_2016,col=c("red","green","deepskyblue","yellow","orange","darkred"))   
> boxplot(DEP_DELAY ~ CARRIER,data = data2015top6,main = "Range of Departure Delay of top 6 airlines in 2015",varwidth = TRUE,notch = TRUE,ylab="Departure Delay",names=top6_2015,col=c("red","green","deepskyblue","yellow","orange","darkred"))   
> boxplot(DEP_DELAY ~ CARRIER,data = data2014top6,main = "Range of Departure Delay of top 6 airlines in 2014",varwidth = TRUE,notch = TRUE,ylab="Departure Delay",names=top6_2014,col=c("red","green","deepskyblue","yellow","orange","darkred"))   
> boxplot(DEP_DELAY ~ CARRIER,data = data2013top6,main = "Range of Departure Delay of top 6 airlines in 2013",varwidth = TRUE,notch = TRUE,ylab="Departure Delay",names=top6_2013,col=c("red","green","deepskyblue","yellow","orange","darkred"))   
> boxplot(DEP_DELAY ~ CARRIER,data = data2012top6,main = "Range of Departure Delay of top 6 airlines in 2012",varwidth = TRUE,notch = TRUE,ylab="Departure Delay",names=top6_2012,col=c("red","green","deepskyblue","yellow","orange","darkred"))   
> boxplot(DEP_DELAY ~ CARRIER,data = data2011top6,main = "Range of Departure Delay of top 6 airlines in 2011",varwidth = TRUE,notch = TRUE,ylab="Departure Delay",names=top6_2011,col=c("red","green","deepskyblue","yellow","orange","darkred"))   


5 Average Departure Delay at Some Airports 
> library(magrittr)    
> original <- c('Dallas/Fort Worth, TX','Detroit, MI', 'Seattle, WA','New York, NY','San Jose, CA','Chicago, IL','Phoenix, AZ','St. Louis, MO','Los Angeles, CA','Orlando, FL','Denver, CO','Miami, FL','Houston, TX','Austin, TX','Las Vegas, NV','Salt Lake City, UT','Tucson, AZ','Boston, MA','San Francisco, CA','Philadelphia, PA','Washington, DC','Atlanta, GA','San Diego, CA','Sacramento, CA','New Orleans, LA','San Antonio, TX','Kansas City, MO','Indianapolis, IN','Portland, OR','Baltimore, MD','Minneapolis, MN','Milwaukee, WI','Pittsburgh, PA','Cleveland, OH','Oakland, CA')   
> data2016top6 %>%   
     filter(ORIGIN_CITY_NAME %in% originals) %>%   
     group_by(ORIGIN_CITY_NAME) %>%    
     summarize(avgstatus = mean(DEP_DELAY)) %>%   
     ggplot(aes(reorder(ORIGIN_CITY_NAME,avgstatus), y= avgstatus)) +   
     geom_point(size=3,color='forestgreen') + coord_flip() +   
     labs(x='Airports',y='Average Departure Delay(in minutes, Early departures show negative numbers.)',title='Mean Departure Delay at Some Airports in 2016')    

> data2016top6 %>%
          filter(ORIGIN_CITY_NAME %in% originals) %>%    
          group_by(ORIGIN_CITY_NAME) %>%    
          summarize(avgstatus = mean(DEP_DELAY)) %>%   
          ggplot(aes(reorder(ORIGIN_CITY_NAME,avgstatus), y= avgstatus)) +   
          geom_point(size=3,color='forestgreen') + coord_flip() +   
     labs(x='Airports',y='Average Departure Delay(Minutes)',title='Departure Delay at Major Airports in 2016')    
> 
> data2015top6 %>%
          filter(ORIGIN_CITY_NAME %in% originals) %>%
          group_by(ORIGIN_CITY_NAME) %>%
          summarize(avgstatus = mean(DEP_DELAY)) %>%
          ggplot(aes(reorder(ORIGIN_CITY_NAME,avgstatus), y= avgstatus)) +
          geom_point(size=3,color='forestgreen') + coord_flip() +
     labs(x='Airports',y='Average Departure Delay(Minutes)',title='Departure Delay at Major Airports in 2015')
> 
> data2014top6 %>%    
          filter(ORIGIN_CITY_NAME %in% originals) %>%    
          group_by(ORIGIN_CITY_NAME) %>%   
          summarize(avgstatus = mean(DEP_DELAY)) %>%    
          ggplot(aes(reorder(ORIGIN_CITY_NAME,avgstatus), y= avgstatus)) +    
          geom_point(size=3,color='forestgreen') + coord_flip() +   
     labs(x='Airports',y='Average Departure Delay(Minutes)',title='Departure Delay at Major Airports in 2014')   
> 
> data2013top6 %>%   
          filter(ORIGIN_CITY_NAME %in% originals) %>%   
          group_by(ORIGIN_CITY_NAME) %>%    
          summarize(avgstatus = mean(DEP_DELAY)) %>%   
          ggplot(aes(reorder(ORIGIN_CITY_NAME,avgstatus), y= avgstatus)) +   
          geom_point(size=3,color='forestgreen') + coord_flip() +    
     labs(x='Airports',y='Average Departure Delay(Minutes)',title='Departure Delay at Major Airports in 2013')    
> 
> data2012top6 %>%
          filter(ORIGIN_CITY_NAME %in% originals) %>%    
          group_by(ORIGIN_CITY_NAME) %>%   
          summarize(avgstatus = mean(DEP_DELAY)) %>%    
          ggplot(aes(reorder(ORIGIN_CITY_NAME,avgstatus), y= avgstatus)) +    
          geom_point(size=3,color='forestgreen') + coord_flip() +    
     labs(x='Airports',y='Average Departure Delay(Minutes)',title='Departure Delay at Major Airports in 2012')    
> 
> data2011top6 %>%   
          filter(ORIGIN_CITY_NAME %in% originals) %>%    
          group_by(ORIGIN_CITY_NAME) %>%    
          summarize(avgstatus = mean(DEP_DELAY)) %>%    
          ggplot(aes(reorder(ORIGIN_CITY_NAME,avgstatus), y= avgstatus)) +    
          geom_point(size=3,color='forestgreen') + coord_flip() +    
     labs(x='Airports',y='Average Departure Delay(Minutes)',title='Departure Delay at Major Airports in 2011')   



6 Mean Arrival Delay at some airports   
> data2016top6 %>%   
     filter(DEST_CITY_NAME %in% destinations) %>%   
     group_by(DEST_CITY_NAME) %>%    
     summarize(avgstatus = mean(ARR_DELAY)) %>%    
     ggplot(aes(reorder(DEST_CITY_NAME,avgstatus), y= avgstatus)) +  
     geom_point(size=3,color='forestgreen') + coord_flip() +  
     labs(x='Airports',y='Average Arrival Delay(in minutes, Early departures show negative numbers.)',title='Mean Departure Delay at Some Airports in 2016')   
> data2016top6 %>%  
          filter(DEST_CITY_NAME %in% destinations) %>%  
          group_by(DEST_CITY_NAME) %>%  
          summarize(avgstatus = mean(ARR_DELAY)) %>%  
          ggplot(aes(reorder(DEST_CITY_NAME,avgstatus), y= avgstatus)) +  
          geom_point(size=3,color='forestgreen') + coord_flip() +  
     labs(x='Airports',y='Average Arrival Delay(Minutes)',title='Arrival Delay at Major Airports in 2016')  
>  
> data2015top6 %>%  
          filter(DEST_CITY_NAME %in% destinations) %>%  
          group_by(DEST_CITY_NAME) %>%  
          summarize(avgstatus = mean(ARR_DELAY)) %>%  
          ggplot(aes(reorder(DEST_CITY_NAME,avgstatus), y= avgstatus)) +  
          geom_point(size=3,color='forestgreen') + coord_flip() +  
     labs(x='Airports',y='Average Arrival Delay(Minutes)',title='Arrival Delay at Major Airports in 2015')   
> 
> data2014top6 %>%  
          filter(DEST_CITY_NAME %in% destinations) %>%   
          group_by(DEST_CITY_NAME) %>%   
          summarize(avgstatus = mean(ARR_DELAY)) %>%   
          ggplot(aes(reorder(DEST_CITY_NAME,avgstatus), y= avgstatus)) +   
          geom_point(size=3,color='forestgreen') + coord_flip() +   
     labs(x='Airports',y='Average Arrival Delay(Minutes)',title='Arrival Delay at Major Airports in 2014')   
> 
> data2013top6 %>%   
          filter(DEST_CITY_NAME %in% destinations) %>%   
          group_by(DEST_CITY_NAME) %>%   
          summarize(avgstatus = mean(ARR_DELAY)) %>%   
          ggplot(aes(reorder(DEST_CITY_NAME,avgstatus), y= avgstatus)) +    
          geom_point(size=3,color='forestgreen') + coord_flip() +   
     labs(x='Airports',y='Average Arrival Delay(Minutes)',title='Arrival Delay at Major Airports in 2013')   
> 
> data2012top6 %>%  
          filter(DEST_CITY_NAME %in% destinations) %>%   
          group_by(DEST_CITY_NAME) %>%   
          summarize(avgstatus = mean(ARR_DELAY)) %>%   
          ggplot(aes(reorder(DEST_CITY_NAME,avgstatus), y= avgstatus)) +   
          geom_point(size=3,color='forestgreen') + coord_flip() +   
     labs(x='Airports',y='Average Arrival Delay(Minutes)',title='Arrival Delay at Major Airports in 2012')   
> 
> data2011top6 %>%   
          filter(DEST_CITY_NAME %in% destinations) %>%   
          group_by(DEST_CITY_NAME) %>%   
          summarize(avgstatus = mean(ARR_DELAY)) %>%   
          ggplot(aes(reorder(DEST_CITY_NAME,avgstatus), y= avgstatus)) +   
          geom_point(size=3,color='forestgreen') + coord_flip() +   
     labs(x='Airports',y='Average Arrival Delay(Minutes)',title='Arrival Delay at Major Airports in 2011')   