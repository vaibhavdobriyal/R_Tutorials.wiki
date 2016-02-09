<h1> Explore ggplot

Install ggplot

    install.packages("ggplot2")
    library(ggplot2)

We will play with msleep dataset already available with R. you can use head or print the dataset to view contents.

    a <- ggplot(data = msleep, aes(x = bodywt, y = sleep_total))
    a

Data set is mssleep and on x axis we have bodywt and on y sleep_total

    a <- a + geom_point()
    a

The above line assumes that you are using defaults to generate aesthetics
Let us bring in labels
   
    a <- a + xlab("Body Weight") + ylab("Total Hours Slept") + ggtitle("Sleep Data plot")
    a

You can also run the above as a code block

    a <- ggplot(data = msleep, aes(x = bodywt, y = sleep_total))
    a <- a + geom_point()
    a <- a + xlab("Body Weight") + ylab("Total Hours Slept") + ggtitle("Sleep Data plot")
    a

This is the bare bone basics
Start exploring more

http://blog.echen.me/2012/01/17/quick-introduction-to-ggplot2/
http://www.noamross.net/blog/2012/10/5/ggplot-introduction.html


