ONEC_lp2ReturnV2 Example:

`
123
`
`lp1 <- O.LP(x="W:/UPDATE/daily_data/20171226/LP/future/lp.ADJ.CT.maincont1C/Day",prod="a")
tradedays <- otoolReadTXT("M:/DataCenter3/Common/CommonBak/InTradeDay.txt","",sep="")[,1]
tradedays <- tradedays[which(tradedays > "2017-01-01" & tradedays < "2017-12-31")]

Prod <- rep("a",5)
BDateTime <- c("2017-10-16","2017-10-17","2017-10-18","2017-10-19","2017-10-20")
EDateTime <- c("2017-10-17","2017-10-18","2017-10-19","2017-10-20","2017-10-23") 

RetInfo <- data.frame(Prod, BDateTime, EDateTime, stringsAsFactors = F)
longOutput <- FALSE
logRet <- FALSE

testRes <- ONEC_lp2ReturnV2(RetInfo, tradedays, lp1, ret.option = "retF", retF.shift = 3, longOutput, logRet)
testRes

longOutput <- TRUE
logRet <- FALSE
testRes <- ONEC_lp2ReturnV2(RetInfo, tradedays, lp1, ret.option = "retF", retF.shift = 3, longOutput, logRet)
testRes

logRet <- TRUE
testRes <- ONEC_lp2ReturnV2(RetInfo, tradedays, lp1, ret.option = "retF", retF.shift = 3, longOutput, logRet)
testRes
`