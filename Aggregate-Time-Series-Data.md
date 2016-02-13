Following sample input data

          utcTimestamp  start end usage reading_interval status meterID alarm is_imputed localAcquisitionTime
1 2015-11-12T00:00:00Z +00:00   0  3558               15    192 334_101    NA      false 2015-11-12T00:00:00Z
2 2015-11-12T00:15:00Z +00:00   0  4048               15    192 334_101    NA      false 2015-11-12T00:15:00Z
3 2015-11-12T00:30:00Z +00:00   0  3609               15    192 334_101    NA      false 2015-11-12T00:30:00Z
4 2015-11-12T00:45:00Z +00:00   0  3706               15    192 334_101    NA      false 2015-11-12T00:45:00Z
5 2015-11-12T01:00:00Z +00:00   0  3867               15    192 334_101    NA      false 2015-11-12T01:00:00Z
6 2015-11-12T01:15:00Z +00:00   0  3000               15    192 334_101    NA      false 2015-11-12T01:15:00Z

Needs to be aggregated based on the last value

Here you go

> names(dat) <- c("utcTimestamp","start", "end", "usage","reading_interval", "status", "meterID", "alarm","is_imputed" ,"localAcquisitionTime")
	> head(dat)
	          utcTimestamp  start end usage reading_interval status meterID alarm is_imputed localAcquisitionTime
	1 2015-11-12T00:00:00Z +00:00   0  3558               15    192 334_101    NA      false 2015-11-12T00:00:00Z
	2 2015-11-12T00:15:00Z +00:00   0  4048               15    192 334_101    NA      false 2015-11-12T00:15:00Z
	3 2015-11-12T00:30:00Z +00:00   0  3609               15    192 334_101    NA      false 2015-11-12T00:30:00Z
	4 2015-11-12T00:45:00Z +00:00   0  3706               15    192 334_101    NA      false 2015-11-12T00:45:00Z
	5 2015-11-12T01:00:00Z +00:00   0  3867               15    192 334_101    NA      false 2015-11-12T01:00:00Z
	6 2015-11-12T01:15:00Z +00:00   0  3000               15    192 334_101    NA      false 2015-11-12T01:15:00Z
	> 
	> dat <- subset(dat,meterID=="334_4")
	> 
	> ##################aggregating data to 30 minutes level to reduce some data###################
	> dat$localAcquisitionTime <- strptime(dat$localAcquisitionTime,format = "%Y-%m-%dT%H:%M:%SZ")
	> library(xts)
	> dat.xts <- xts(x = dat[, c(4)], order.by = dat[, "localAcquisitionTime"])
	> head(dat.xts)
	                    [,1]
	2014-10-27 00:00:00 5153
	2014-10-27 00:10:00 9608
	2014-10-27 00:20:00 8955
	2014-10-27 00:30:00 9522
	2014-10-27 00:40:00 9446
	2014-10-27 00:50:00 9653
	> names(dat.xts) <- c("usage")
	> #defining the level to aggregate - 30 minutes in our case
	> ep <- endpoints(dat.xts, "minutes", 30)
	> #finally performing the aggregation
	> dat.xts30mins <- period.apply(dat.xts,ep,sum)
	> head(dat.xts30mins)
	                    usage
	2014-10-27 00:20:00 23716
	2014-10-27 00:50:00 28621
	2014-10-27 01:20:00 28994
	2014-10-27 01:50:00 28176
	2014-10-27 02:20:00 27271
	2014-10-27 02:50:00 27560
	> 